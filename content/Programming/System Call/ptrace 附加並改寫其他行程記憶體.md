

`ptrace`(process trace)是 Linux 提供給 tracer(追蹤者)觀察與控制 tracee(被追蹤者)執行的單一系統呼叫,gdb、strace、以及各種 debugger/注入工具都建立在它之上。介面集中在一個函式:

```c
long ptrace(enum __ptrace_request request, pid_t pid, void *addr, void *data);
```

`request` 決定操作類型,其餘參數語意隨 request 改變。

## 核心模型

ptrace 的語意是「tracer 讓 tracee 進入 stopped 狀態,在停止期間讀寫它的記憶體與暫存器,再令它繼續」。

1. **建立追蹤關係**——兩條路徑:
    
    - `PTRACE_TRACEME`:tracee 自己呼叫,表示「我的父行程要追蹤我」,通常接著 `execve`,用於 debugger 啟動子行程。
    - `PTRACE_ATTACH` / `PTRACE_SEIZE`:tracer 附加到已存在的行程。`ATTACH` 會送 `SIGSTOP`;`SEIZE`(Linux 3.4+)不強制停止,行為較乾淨,配合 `PTRACE_INTERRUPT` 使用,是現在推薦的方式。
2. **同步**——附加後,tracee 每次進入 trace-stop,tracer 必須以 `waitpid(pid, &status, 0)` 回收狀態。沒有 `waitpid` 收到停止事件之前,不能保證 tracee 已真的停住、暫存器與記憶體處於可讀的穩定狀態。
    
3. **操作**——停止期間做 PEEK/POKE、GETREGS/SETREGS 等。
    
4. **恢復**——`PTRACE_CONT`、`PTRACE_SYSCALL`(在下次 syscall 進出時再停)、`PTRACE_SINGLESTEP`(單步)。
    
5. **卸離**——`PTRACE_DETACH`,tracee 恢復正常執行。
    

## 讀寫記憶體的三種方式

**(a) PTRACE_PEEKDATA / PTRACE_POKEDATA**——經典介面,但以 word(64 位元機器上 8 bytes)為單位,一次一字,語意彆扭:PEEK 的回傳值是資料本身,因此要用 `errno` 區分「讀到的值剛好是 -1」與「真的出錯」。改寫大範圍時呼叫次數多、效率差。

```c
errno = 0;
long word = ptrace(PTRACE_PEEKDATA, pid, addr, NULL);
if (word == -1 && errno) { /* 處理錯誤 */ }

ptrace(PTRACE_POKEDATA, pid, addr, (void *)new_word);
```

**(b) /proc/<pid>/mem**——把目標行程位址空間當檔案,`pread`/`pwrite` 到指定 offset(即虛擬位址)。可一次搬大塊,是現在搬資料的常用手段。需對應的存取權限,寫入通常仍需 attach。

**(c) process_vm_readv / process_vm_writev**(Linux 3.2+)——在兩個行程位址空間之間直接搬 iovec,單次 syscall 搬多段、不需逐字,效能最好。但它**不走 ptrace-stop 機制**,因此對一個正在跑的 tracee 寫入會有 race;要安全改寫仍應先讓它停住。

三者的權限檢查都受下節約束。

## 權限與安全邊界

能不能附加由 `ptrace_may_access()` 核心檢查決定,主要因素:

- **同一 uid / 身分**:預設只能追蹤與自己 real uid 相符、且沒有提權(setuid)過的行程。
- **CAP_SYS_PTRACE**:具此 capability(通常是 root)可跨越同 uid 限制。
- **Yama `ptrace_scope`**(`/proc/sys/kernel/yama/ptrace_scope`):
    - `0`:傳統行為,同 uid 即可。
    - `1`(多數發行版預設):只能追蹤自己的**直系子孫**,除非子行程用 `PR_SET_PTRACER` 顯式授權某個 tracer。
    - `2`:僅 CAP_SYS_PTRACE。
    - `3`:完全停用 ptrace,且不可逆(直到重開機)。

這也是為什麼在預設系統上,即使同一個使用者,attach 到一個非子孫行程(例如先前已啟動的程式)常會得到 `EPERM`——是 `ptrace_scope=1` 擋下,不是程式寫錯。除錯時可暫時 `echo 0 > /proc/sys/kernel/yama/ptrace_scope`(需 root)。

一個行程同時只能被一個 tracer 追蹤;重複 attach 會失敗。

## 最小可用範例:改寫某位址的一個字

以下程式 attach 到指定 PID,讀出某虛擬位址的值,寫回一個新值,再卸離。位址你得先知道(例如從 `/proc/<pid>/maps`、符號表或先前洩漏):

```c
#define _GNU_SOURCE
#include <sys/ptrace.h>
#include <sys/wait.h>
#include <sys/user.h>
#include <stdio.h>
#include <stdlib.h>
#include <errno.h>

int main(int argc, char **argv) {
    if (argc != 3) { fprintf(stderr, "usage: %s <pid> <hex_addr>\n", argv[0]); return 1; }
    pid_t pid = atoi(argv[1]);
    void *addr = (void *)strtoul(argv[2], NULL, 16);

    // 1. 附加並等待 tracee 停止
    if (ptrace(PTRACE_ATTACH, pid, NULL, NULL) == -1) { perror("ATTACH"); return 1; }
    int status;
    if (waitpid(pid, &status, 0) == -1) { perror("waitpid"); return 1; }
    if (!WIFSTOPPED(status)) { fprintf(stderr, "tracee 未如預期停止\n"); return 1; }

    // 2. 讀出原值
    errno = 0;
    long orig = ptrace(PTRACE_PEEKDATA, pid, addr, NULL);
    if (orig == -1 && errno) { perror("PEEKDATA"); goto detach; }
    printf("原值 @ %p = 0x%lx\n", addr, orig);

    // 3. 寫入新值
    long newval = 0x1337;
    if (ptrace(PTRACE_POKEDATA, pid, addr, (void *)newval) == -1) { perror("POKEDATA"); goto detach; }
    printf("已寫入 0x%lx\n", newval);

detach:
    // 4. 卸離,tracee 恢復執行
    ptrace(PTRACE_DETACH, pid, NULL, NULL);
    return 0;
}
```

編譯執行:

```
gcc -O2 -o poke poke.c
sudo ./poke 12345 0x55a3f0b01020
```

若要改寫暫存器(例如劫持控制流),把步驟 2–3 換成:

```c
struct user_regs_struct regs;
ptrace(PTRACE_GETREGS, pid, NULL, &regs);
regs.rip = 0x...;        // x86-64
ptrace(PTRACE_SETREGS, pid, NULL, &regs);
```

注意 `user_regs_struct` 是架構相依的(x86-64 用 `rip`/`rsp`,aarch64 則是 `regs[]`/`pc`,且較新核心偏好用 `PTRACE_GETREGSET` + iovec 這套架構無關介面)。

## 實務上的坑

- **word 對齊與殘值**:POKEDATA 一次寫整個 word。要改寫不到一個 word 的欄位,得先 PEEK 出原 word、改掉目標 bytes、再 POKE 回去,否則會覆寫相鄰資料。
- **ASLR**:目標位址在每次執行都變動,硬編位址無意義,須在執行期從 `/proc/<pid>/maps` 解析模組載入基底再加 offset。
- **多執行緒**:ptrace 以 thread(LWP)為單位,`PTRACE_ATTACH` 只附加單一 thread。要控制整個行程須對每個 TID 分別處理,或用 `PTRACE_SEIZE` 搭配適當選項,否則其他 thread 仍在跑並可能改動你正在讀的記憶體。
- **W^X / 寫保護頁**:程式碼段通常是唯讀。ptrace 的 POKE 走核心路徑,能寫入唯讀使用者頁(這正是 debugger 下中斷點的原理:把目標位元組換成 `int3`=`0xCC`,命中後再還原);但 `process_vm_writev` 不行,它會對唯讀頁回 `EFAULT`。

需要的話我可以接著示範:下軟體中斷點的完整流程、用 `/proc/<pid>/maps` 做 ASLR-aware 的位址解析,或把共享函式庫注入目標行程(`mmap`+`dlopen` 式注入)。