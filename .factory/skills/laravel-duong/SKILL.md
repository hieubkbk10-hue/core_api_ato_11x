---
name: laravel-duong
description: Laravel Dương coding standard for this APIato/Laravel project. Use when writing, reviewing, refactoring, or explaining Laravel/APIato code in this repository, especially syntax choices, conventions, model/table rules, request/action/task flow, repository criteria, transformers, and business thinking in the style of sư phụ Dương.
---

# Laravel Dương

Skill này giữ “vibe code” của sư phụ Dương cho dự án Laravel/APIato này: viết code đúng cú pháp, đúng skeleton, ít magic string, dễ trace, dễ refactor, và có tư duy nghiệp vụ trước khi sửa code.

## Khi nào dùng skill này

Dùng skill này khi user yêu cầu:

- Viết hoặc sửa feature Laravel/APIato trong repo này.
- Review cú pháp, convention, model, migration, request, action, task, repository, transformer.
- Giải thích vì sao một cú pháp tốt hơn kiểu Laravel Docs cơ bản hoặc kiểu dev non.
- Tạo ghi chú học tập về chuẩn code của dự án.
- Phân tích nghiệp vụ trước khi thiết kế flow code.

## 6 phần chính

### 1) Syntax / Cú pháp chuẩn dự án

Reference chính: [01-syntax-cu-phap.md](references/01-syntax-cu-phap.md)

Luôn ưu tiên:

- Method/class/object hơn magic string.
- Explicit mapping hơn framework tự đoán.
- Ship Parent class hơn raw Laravel class.
- Request/Action/Task/Repository/Transformer đúng flow APIato.
- Validation bằng `Rule::exists()` / `Rule::unique()` khi dính database.
- `cascadeOnDelete()` / `nullOnDelete()` hơn `onDelete('...')`.

### 2) Convention / Vibe Framework

Reference skeleton: [02-convention-vibe-framework.md](references/02-convention-vibe-framework.md)

Mục tiêu: giữ naming, folder structure, file naming, route naming, class naming, method naming và code formatting đồng bộ với repo.

### 3) Architecture / Layer Flow

Reference skeleton: [03-architecture-layer-flow.md](references/03-architecture-layer-flow.md)

Mục tiêu: giữ đúng trách nhiệm từng layer:

- Route chỉ khai báo endpoint.
- Request validate input và access.
- Controller mỏng.
- Action điều phối use case.
- Task xử lý business/database.
- Repository quản lý query/filter.
- Transformer quản lý output API.

### 4) Code Quality / Maintainability

Reference skeleton: [04-code-quality-maintainability.md](references/04-code-quality-maintainability.md)

Mục tiêu: code dễ đọc, dễ sửa, ít lỗi dây chuyền, có type rõ, transaction đúng, không lạm dụng shortcut.

### 5) Database / API Safety

Reference skeleton: [05-database-api-safety.md](references/05-database-api-safety.md)

Mục tiêu: migration, relation, validation, response API, performance và security phải an toàn khi đi lâu dài.

### 6) Business Thinking / Tư duy nghiệp vụ

Reference skeleton: [06-business-thinking.md](references/06-business-thinking.md)

Mục tiêu: trước khi code phải hiểu domain rule, vai trò người dùng, ownership, trạng thái, side effect, notification, realtime, edge case và rollback.

## Cách làm khi được giao task

1. Đọc code hiện tại trước, không đoán convention.
2. Xác định task thuộc phần nào trong 6 phần trên.
3. Nếu liên quan cú pháp, đọc `01-syntax-cu-phap.md` trước.
4. Giữ đúng flow APIato của repo, không viết Laravel CRUD tự do.
5. Khi đề xuất code, giải thích ngắn vì sao cú pháp đó tốt hơn kiểu viết non.
6. Sau khi sửa file, chạy validator phù hợp theo repo.

## Nguyên tắc lõi

- `Method over magic string`
- `Explicit over implicit`
- `Model as source of truth`
- `Ship Parent first`
- `Request as endpoint contract`
- `Thin Controller`
- `Action Task flow`
- `Repository Criteria`
- `Transformer response`
- `Business rule before code`
