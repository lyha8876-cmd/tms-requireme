# TMS — Hệ thống Quản lý Đào tạo (ICTU)

## Thông tin dự án
- **Môn học:** Phân tích và Quản lý Yêu cầu (AMS331)
- **Sinh viên thực hiện:** Lý Thị Hà (`dtc241200006`)
- **Thời gian:** 12 tháng (3 Phase: MVP, Enhanced, Advanced)
- **Team:** 12 người (3 BA, 5 Dev, 2 QA, 1 PO, 1 RE Lead)
- **Mô hình:** Hybrid (upfront planning + Agile/Scrum)

---

## Cấu trúc quản lý yêu cầu (Requirements Management)

### Phân cấp yêu cầu (Tháp NEED → FEAT → UC → SUPL)
- **NEED** → Epic Issue (`feature` + `NEED-xx`) kết hợp **Milestone** theo giai đoạn (Phase 1–3)
- **FEAT** → Epic Issue với label `feature` (chứa Task List liên kết các UC con)
- **UC** → Issue với label `use-case` (User Story + Acceptance Criteria + Main/Exception Flows)
- **SUPL** → Issue với label `non-functional` + nhóm `FURPS-*`
- **CR** → Issue với label `change-request` (quy trình kiểm soát thay đổi & phê duyệt CCB)

### Trạng thái yêu cầu trên GitHub Projects (Kanban 6 cột)

| Cột Projects | Ý nghĩa |
| --- | --- |
| **Backlog** | Yêu cầu đã được ghi nhận nhưng chưa ưu tiên cho sprint hiện tại |
| **In Analysis** | BA đang phân tích, làm rõ nghiệp vụ và viết acceptance criteria |
| **Specified** | Đã đặc tả đầy đủ, có acceptance criteria, sẵn sàng cho Developer (`ready-for-dev`) |
| **In Development** | Developer đang code (có branch/PR liên kết) |
| **In Review** | QA đang kiểm thử, PR đang được review |
| **Done** | Đã merge, đã deploy staging/production và đã verify |

### Traceability & Tự động hóa
- Mỗi Epic **FEAT** chứa Task List (`- [ ] #...`) liên kết trực tiếp đến các **UC** con.
- Mỗi **UC** đều ghi rõ `FEAT ID` và mention Issue **FEAT** cha.
- Mỗi **SUPL** liên kết rõ đến các **FEAT/UC** chịu tác động và phân loại `FURPS+`.
- Mỗi Pull Request phải mention ít nhất 1 Issue (`Closes #...`) để tự động đóng issue khi merge.
- Workflow [`check-traceability.yml`](.github/workflows/check-traceability.yml) chạy định kỳ 9h sáng thứ Hai hàng tuần (và hỗ trợ chạy thủ công) để tự động phát hiện UC mồ côi chưa liên kết FEAT.

---

## Liên kết nhanh
- [Tạo yêu cầu mới (Issue Templates)](https://github.com/lyha8876-cmd/tms-requireme/issues/new/choose)
- [Danh sách Issues](https://github.com/lyha8876-cmd/tms-requireme/issues)
- [Bộ Labels](https://github.com/lyha8876-cmd/tms-requireme/labels)
- [Milestones (3 Phase)](https://github.com/lyha8876-cmd/tms-requireme/milestones)
- [Ma trận Traceability (NEED → FEAT → UC → SUPL)](docs/TRACEABILITY_MATRIX.md)
- [GitHub Actions Workflows](https://github.com/lyha8876-cmd/tms-requireme/actions)
