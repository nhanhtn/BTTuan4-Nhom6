# Buggy PHP Lab

Project PHP mini cho sinh viên thực hành tìm lỗi và sửa lỗi.

## Mục tiêu bài tập

Sinh viên cần:

1. Chạy được project trong môi trường local.
2. Tìm tối thiểu 8 lỗi trong source code.
3. Phân loại mỗi lỗi vào 1 trong 2 nhóm:
   - `syntax`
   - `logic`
4. Sửa tất cả lỗi để các trang hoạt động đúng.

## Cách chạy

Yêu cầu:

- PHP 8.1 trở lên

Chạy built-in server:

```bash
php -S localhost:8000
```

Mở trình duyệt:

```text
http://localhost:8000
```

## Các trang cần kiểm tra

- `/` hoặc `/?page=dashboard`
- `/?page=orders`
- `/?page=checkout`
- `/?page=customers`
- `/?page=reports`
- `/?page=settings`

## Gợi ý

- Có cả lỗi khiến trang bị `parse error`.
- Có lỗi không làm crash trang, nhưng trả ra kết quả sai.
- Không cần database, dữ liệu mẫu nằm trong thư mục `data/`.
- Nên dùng `php -l <file>` để kiểm tra syntax từng file.

## Kết quả mong đợi

Sau khi sửa xong:

- Tất cả route đều mở được.
- Số liệu trên dashboard hợp lý.
- Danh sách đơn hàng hiển thị đúng.
- Tính toán checkout đúng logic.
- Báo cáo và cài đặt không còn lỗi syntax.

# Các lỗi tìm được
1. Lỗi syntax
+ File report.php: thiếu dấu ngoặc tròn đóng ở dòng 15
Code sửa:
`foreach ($totalsByCategory as $category => $total) {
    $reportRows[] = strtoupper($category) . ': $' . number_format($total, 2);
}`
+ File customers.php: thiếu dấu chấm phẩy dòng 3
Code sửa:
`$activeCustomers = [];`
+ File settings.php: thiếu dấu phẩy ở dòng 5
Code sửa:
`$config = [
    'currency' => 'USD',
    'timezone' => 'Asia/Ho_Chi_Minh',
    'language' => 'en',
];`
2. Lỗi logic
+ File checkout.php: lỗi logic $discountPercent = 10 sửa thành $discountPercent = 0.1;
Code sửa:
`$discountPercent = 0.1;
$discountValue = $subtotal * $discountPercent;`
+ File orders.php: Lỗi logic newest item thì id phải giảm dần
'usort($pendingOnly, function (array $left, array $right): int {
    return $left['id'] <=> $right['id'];
});
'
Code sửa:
'usort($pendingOnly, function (array $left, array $right): int {
    return $right['id'] <=> $left['id'];
});
'

+ File orders.php: Lỗi logic chưa kiểm tra chặt chẽ biến $order
'foreach ($orders as $order) {
    if ($order['status'] != 'completed') {
        $pendingOnly[] = $order;
    }
}
'
Code sửa:
'foreach ($orders as $order) {
    if ($order['status'] === 'pending') {
        $pendingOnly[] = $order;
    }
}
'
+ File dashboard.php: Lỗi tính lợi nhuận "$totalRevenue += $item['qty'];", phải lấy item nhân thêm với giá tiền.
Code sửa:
` foreach ($order['items'] as $item) {
        $totalRevenue += $item['qty'] * $item['price'] ;
    }`
+ File dashboard.php: Lỗi lowStockItem thì stock của product phải nhỏ hơn 5.
Code sửa:
`foreach ($products as $sku => $product) {
    if ($product['stock'] < 5) {
        $lowStockItems[] = $sku . ' - ' . $product['name'];
    }
}`