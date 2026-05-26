# Phân tích lỗi logic - ProductService.updateStock()

## 3 lỗi phát hiện:

**1. Quên gọi save()**
- Không có `productRepository.save(product)`
- Hậu quả: Dữ liệu không được lưu vào DB

**2. Sai loại Exception**
- Dùng `IllegalStateException` (lỗi hệ thống)
- Đúng phải là `IllegalArgumentException` (lỗi nghiệp vụ)

**3. Thiếu validation quantityChange = 0**
- Không xử lý trường hợp thay đổi = 0
- Gây gọi DB vô ích