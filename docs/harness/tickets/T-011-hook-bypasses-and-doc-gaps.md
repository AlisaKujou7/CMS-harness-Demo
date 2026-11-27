# T-011: ปิดช่องโหว่ตกค้างของ git-guard และเก็บตกเอกสารจาก T-009

## Ticket

- **Requirement:** 08-GIT-WORKFLOW §16.1 (การบังคับใช้ quality gate), `CLAUDE.md` และ `docs/harness/workflow.md`
- **ที่มา:** ตรวจซ้ำจากการส่งลิงก์รีวิว <https://claude.ai/artifact/QncuWeu6ar6ugeBvzpUkXK> (2026-11-27) เทียบกับผลของ T-009 (`0e936bd`)
- **ปัญหา:**
  1. `readInnerCommands` ใน `tools/gates/git-guard.mjs` ไม่ส่งต่อค่า `addsUnstaged` ทำให้ `bash -c 'git commit -a -m "green(...)"'` หรือการระบุ path ใน shell string ข้ามการตรวจขอบเขตไฟล์ของ Contract ได้
  2. `FIRST_MESSAGE` จับเฉพาะ `-m ` ที่มีช่องว่างคั่น ไม่จับ `--message`, `--message=` หรือ `-m"..."` ทำให้สั่ง `git commit --message "feat(...)" -m "red(...)"` เพื่อหลอกว่าเป็นขั้น `red` แล้วข้าม gate ได้
  3. คำสั่งใน `SHOWS_TEXT` (เช่น `echo`, `printf`) ยกเว้นสตริงใน double quotes ทั้งก้อนโดยไม่ตรวจ command substitution ทำให้ `echo "$(git commit -m 'feat(...)')"` ได้ `allow` ทั้งที่ shell รัน `git commit` จริง
  4. เอกสารหลังจบ T-009 มีจุดคลาดเคลื่อน: `STATUS.md` ยังไม่มีหมายเหตุเรื่อง DoD ของ T-001–T-004 ตามที่ T-009 ระบุไว้, `T-009` ติ๊ก `[x]` ข้อ CI บน PR ใหม่ทั้งที่ยังไม่ได้เปิด PR รันจริง และ `docs/harness/README.md` ยังระบุตัวเลข `self-test` เป็น 30/30 และกฎ 10 ข้อ
- **Branch:** `feature/ci-hook-review-2` (ต่อจาก T-009 และ T-010)

## Contract

**สถานะ:** อนุมัติแล้ว

### ขอบเขต

1. **`addsUnstaged` ในคำสั่งซ้อน:** ให้ `readInnerCommands` และ `classifyGitCommand` ส่งต่อค่า `addsUnstaged` จากคำสั่งภายใน `bash -c`, `sh -c`, `zsh -c`, `dash -c`, `eval`, `pwsh -Command` และ `cmd /c` เพื่อปฏิเสธ `red`/`green` ที่ใช้ `-a`, `--all`, `--include`, `--only` หรือระบุ path ไฟล์ใน shell string
2. **อ่าน `red`/`green` จาก flag ข้อความแรกทุกรูปแบบ:** ปรับการอ่าน message flag แรกให้รองรับทั้ง `-m "..."`, `-am "..."`, `-m"..."`, `--message "..."` และ `--message="..."` โดยถ้าข้อความแรกไม่ใช่ `red(` หรือ `green(` ต้องไม่ให้ `-m` ถัดไปเปลี่ยนชนิด commit ได้
3. **ตรวจ command substitution ใน double quotes:** แยกคำสั่งภายใน `$(...)` และ `` `...` `` ที่ไม่ได้ escape ใน double-quoted string ไปตรวจผ่าน `classifyGitCommand` (รวมถึงกรณีที่คำสั่งด้านนอกอยู่ใน `SHOWS_TEXT`) โดยยังคงอนุญาต single quotes `'$(git commit ...)'` และข้อความธรรมดา เช่น `echo "git commit"`
4. **ADR, เอกสาร Gate และ Self-test:**
   - เพิ่มเทสต์ใน `tools/gates/git-guard.test.mjs` และเพิ่มกรณีทดสอบจริงใน `tools/gates/self-test.mjs`
   - บันทึกการเปลี่ยนแปลงใน `docs/adr/0021-hook-bypass-followups.md` และอัปเดต `docs/quality/gates.md`
   - อัปเดตตัวเลขจำนวนกรณี `self-test` และตารางกฎของ hook ใน `docs/harness/README.md` ให้ตรงความจริง
5. **เก็บตกเอกสารของ T-009:**
   - เพิ่มหมายเหตุใน `docs/harness/STATUS.md` อธิบาย DoD ของ T-001 ถึง T-004 ที่ไม่ได้ติ๊กย้อนหลัง และสรุปรายการจากรีวิวรอบสอง (`QncuWeu6ar6ugeBvzpUkXK`)
   - แก้ DoD ข้อ CI บน PR ใหม่ใน `docs/harness/tickets/T-009-hook-review-2.md` จาก `[x]` เป็น `[ ]` พร้อมระบุเหตุผลตามจริงว่ายังไม่ได้เปิด PR รันบน GitHub
6. **แก้ Dependency CVE ใหม่ของ `effect` (ขยายขอบเขตหลังรัน Gate รอบแรก):**
   - เพิ่ม `effect@<=3.22.0: ^3.22.1` ใน `overrides` ของ `pnpm-workspace.yaml` และอัปเดต `pnpm-lock.yaml` เพื่อแก้ `GHSA-7589-6fvf-x4pw` (ระดับ `high` ที่ดึงมาผ่าน `@prisma/config`) พร้อมบันทึกใน `docs/quality/gates.md`

### นอกขอบเขต

- การติ๊กช่อง DoD ย้อนหลังในไฟล์ `T-001` ถึง `T-004` (บันทึกหมายเหตุใน `STATUS.md` แทนตามข้อตกลงไม่แก้ประวัติย้อนหลัง)
- การป้องกัน `git commit` ที่เขียนลงไฟล์สคริปต์แยก หรือการแก้ไขไฟล์ `reports/gate-pass.json` และ `docs/harness/state.json` โดยตรง
- การ push หรือเปิด PR บน GitHub (รอคำสั่งแยกจากผู้ใช้)

### ไฟล์ที่แก้ได้

- `tools/gates/git-guard.mjs`
- `tools/gates/git-guard.test.mjs`
- `tools/gates/self-test.mjs`
- `docs/adr/0021-hook-bypass-followups.md` (ไฟล์ใหม่)
- `docs/quality/gates.md`
- `docs/harness/README.md`
- `docs/harness/STATUS.md`
- `docs/harness/tickets/T-009-hook-review-2.md`
- `docs/harness/state.json`
- `docs/harness/tickets/T-011-hook-bypasses-and-doc-gaps.md` (ไฟล์ใหม่)
- `docs/harness/handoffs/T-011.md` (ไฟล์ใหม่)
- `pnpm-workspace.yaml` (ขยาย Contract หลังเจอ advisory ใหม่ตอนรัน gate)
- `pnpm-lock.yaml` (ขยาย Contract หลังเจอ advisory ใหม่ตอนรัน gate)

### Definition of Done

- [x] มี commit `red` และ `green` โดยเทสต์ในขั้น Red ล้มแยกกันตามเหตุผลที่ถูกต้อง
- [x] คำสั่งตัวอย่างทั้ง 3 ช่องโหว่ (`bash -c "git commit -a -m 'green(...)'"`, `git commit --message "feat(...)" -m "red(...)"`, `echo "$(git commit -m 'feat(...)')"`) ถูกปฏิเสธทั้งใน unit test และ `gate:self-test`
- [x] คำสั่งปกติที่ต้องไม่ถูกรบกวน (`echo "git commit"`, `echo '$(git commit -m x)'`, `git commit --message "red(ci): ..."`) ทำงานถูกต้องตามเดิม
- [x] เอกสาร `STATUS.md`, `T-009`, `README.md`, `gates.md` และ `ADR-0021` ตรงกับความจริง
- [x] `pnpm gate` และ `pnpm gate:self-test` ผ่านครบทุกขั้น

### ความเสี่ยง

- **ความซับซ้อนของฟังก์ชันเกินเพดาน ESLint (`M-CPX`):** แยกฟังก์ชันย่อยให้ชัดเจน ไม่ให้เกินขีดจำกัดความยาวและ complexity
- **อ่าน `$()` ซ้อนหรือข้อความ heredoc ผิดพลาด:** ตัด data heredoc ออกก่อนเหมือนเดิม และอ่านเฉพาะ `$(...)` หรือ `` `...` `` ที่ไม่ได้ถูก escape ด้วย `\` ใน double quotes โดยจำกัดความลึก `MAX_DEPTH`
- **Docker ไม่ได้เปิดทำให้รัน `pnpm gate` เต็มรอบไม่ได้:** แจ้งให้ผู้ใช้เปิด Docker Desktop ก่อนเข้าขั้น Gate เพื่อไม่ให้ค้างหลัง `green`

### การอนุมัติ

- **ผู้อนุมัติ:** ผู้ใช้ ผ่านแชต ("อนุมัติ Contract T-011", และอนุมัติขยาย Contract เรื่อง `effect` + ติดตั้ง Playwright Chromium ด้วย "ต่อเลย")
- **วันที่:** 2026-11-27

## Red

รัน `node --test tools/gates/git-guard.test.mjs` ได้ 76 กรณี ผ่าน 66 ล้ม 10 โดยทั้ง 10 กรณีเป็นของ T-011 และล้มแยกกันตามเหตุผลที่ถูกต้อง:

- 3 กรณีล้มด้วย `'allow' !== 'deny'` เพราะ `bash -c`, `sh -c` และ `eval` ไม่ได้ส่งค่า `addsUnstaged` กลับมา
- 3 กรณีล้มด้วย `'red' !== null` เพราะ `--message`, `--message=` และ `-m"..."` ถูกข้ามไปอ่าน `-m "red(...)"` ตัวถัดไป
- 1 กรณีล้มด้วย `null !== 'red'` เพราะ `--message "red(...)"` ตัวแรกไม่ถูกนับเป็น `red`
- 3 กรณีล้มด้วย `false !== true` เพราะ `$(git commit ...)`, `` `git commit ...` `` และ `$(git push ...)` ใน double quotes ของ `echo`/`printf` ไม่ถูกตรวจ
- 2 กรณีที่เป็นตัวกัน regression (`still allows a staged-only green commit inside bash -c` และ `leaves single-quoted and escaped substitutions alone`) ผ่านอยู่แล้ว

```text
✖ refuses -a inside bash -c on a green commit
✖ refuses file paths inside sh -c on a red commit
✖ refuses --all inside eval on a green commit
✖ holds a commit with --message ordinary before -m red to the gate
✖ holds a commit with --message= ordinary before -m red to the gate
✖ holds a commit with attached -m"ordinary" before -m red to the gate
✖ reads red or green from --message, --message= and attached -m when first
✖ counts $(git commit ...) inside echo double quotes as a commit
✖ counts backtick git commit inside echo double quotes as a commit
✖ counts $(git push ...) inside printf double quotes as a push
ℹ tests 76  pass 66  fail 10
```
