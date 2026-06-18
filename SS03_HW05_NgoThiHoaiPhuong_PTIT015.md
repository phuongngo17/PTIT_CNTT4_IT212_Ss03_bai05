# 1. Phân tích & Thiết kế nghiệp vụ

## Mục tiêu

Khi người dùng xem chi tiết một sản phẩm, hệ thống tự động đề xuất các sản phẩm liên quan dựa trên lịch sử mua hàng của người dùng.

## Input

* User ID
* Product ID đang xem
* Purchase History của người dùng
* Danh sách sản phẩm trong hệ thống

## Output

* Danh sách sản phẩm gợi ý (Top N Recommendations)

## Luồng xử lý

```text
User xem Product A
        |
        v
Lấy User ID hiện tại
        |
        v
Truy xuất lịch sử mua hàng
        |
        v
Phân tích các sản phẩm đã mua
        |
        v
Tìm các sản phẩm liên quan
        |
        v
Xếp hạng độ phù hợp
        |
        v
Trả về Top N sản phẩm gợi ý
```

# 2. Workflow Prompt cho Antigravity

## Prompt 1 – Phân tích nghiệp vụ

Bạn là Senior Business Analyst.

Khách hàng đưa ra yêu cầu:

"Tôi muốn hệ thống tự động gợi ý các sản phẩm liên quan khi người dùng đang xem một món đồ, dựa trên lịch sử mua hàng của họ."

Hãy:

1. Phân tích yêu cầu nghiệp vụ.
2. Xác định Actor.
3. Xác định Input và Output.
4. Xác định Preconditions.
5. Xác định Main Flow.
6. Xác định Alternative Flow.
7. Xác định Business Rules.
8. Liệt kê các Edge Cases.

Xuất kết quả theo chuẩn SRS.

---

## Prompt 2 – Sinh Use Case Description

Dựa trên kết quả phân tích ở bước trước.

Hãy tạo Use Case Description cho module AI Product Recommendation gồm:

* Use Case ID
* Use Case Name
* Description
* Primary Actor
* Preconditions
* Trigger
* Main Flow
* Alternative Flow
* Postconditions
* Exception Flow

Xuất theo định dạng SRS.

---

## Prompt 3 – Sinh Functional Requirements

Dựa trên Use Case vừa tạo.

Hãy xây dựng Functional Requirements.

Yêu cầu:

* Mỗi yêu cầu có mã FR-ID.
* Mô tả rõ Input.
* Mô tả Processing Logic.
* Mô tả Output.
* Đặc tả các trường hợp:
  * Không có lịch sử mua hàng.
  * Sản phẩm đã ngừng kinh doanh.
  * Không tìm thấy sản phẩm liên quan.
  * Người dùng chưa đăng nhập.

Xuất dưới dạng bảng:

| FR-ID | Requirement | Input | Processing | Output |

---

## Prompt 4 – Sinh Data Dictionary

Dựa trên Functional Requirements.

Hãy xây dựng Data Dictionary sơ bộ.

Bao gồm:

* User
* Product
* PurchaseHistory
* RecommendationResult

Xuất dưới dạng bảng:

| Entity | Attribute | Data Type | Description |

---

## Prompt 5 – Review SRS

Đóng vai Senior System Analyst.

Review toàn bộ tài liệu SRS vừa tạo.

Kiểm tra:

* Thiếu Business Rule nào không.
* Thiếu Edge Case nào không.
* Có mâu thuẫn logic nào không.
* Có yêu cầu nào chưa đo lường được không.

Xuất danh sách Improvement Recommendations.
