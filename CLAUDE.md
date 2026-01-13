⚠️ NEVER MERGE PULL REQUESTS WITHOUT EXPLICIT USER PERMISSION
Never use `gh pr merge` unless explicitly instructed by the user

### Branch Protection (2026-01)
- **เปลี่ยนแปลง**: กฎ "Never merge without permission" ถูกบังคับโดย GitHub แล้ว
- **ผลลัพธ์**: ไม่ต้องพึ่งพา AI หรือคนจำกฎนี้อีกต่อไป
- **หลักการ**: Automate what can be automated

#### Manual Testing Checklist
Before pushing any changes:
- [ ] Run the build command successfully.
- [ ] Verify there are no new build warnings or type errors.
- [ ] Test all affected pages and features.
- [ ] Check the browser console for errors.