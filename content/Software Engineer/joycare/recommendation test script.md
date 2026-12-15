```python
from sqlalchemy import select, func
from app.core.config import get_settings
from app.core.database import Database
from app.models import Assessment, CaregiverProfile
s = get_settings(); db = Database(s.DATABASE_URL, s.DB_BUSY_TIMEOUT_MS)
print(s.DATABASE_URL)
with db.ReadSession() as x:
    print('caregivers', x.scalar(select(func.count()).select_from(CaregiverProfile)))
    print('assessments', x.scalars(select(Assessment.assessment_id)).all())
```
