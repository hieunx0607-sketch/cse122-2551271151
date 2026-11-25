# PHÂN TÍCH CẤU TRÚC TRANG WEB TRƯỜNG ĐẠI HỌC THỦY LỢI (TLU)

**Website phân tích:** https://tlu.edu.vn/

## I. Nhận diện cấu trúc trang web theo tư duy bố cục

### 1. Tổng quan cấu trúc

Trang chủ Trường Đại học Thủy lợi được phân tích theo dạng bố cục nhiều
tầng (Multi-section Layout). Các thành phần được sắp xếp theo chiều dọc
từ trên xuống dưới:

1.  Header -- Phần đầu trang.
2.  Navigation -- Thanh điều hướng.
3.  Banner -- Khu vực ảnh quảng bá.
4.  Main Content -- Nội dung chính.
5.  News -- Khu vực tin tức, thông báo và sự kiện.
6.  Statistics -- Khu vực thống kê.
7.  Academic Units -- Các đơn vị đào tạo.
8.  Footer -- Phần chân trang.

**Lưu ý:** Đây là cấu trúc bố cục đề xuất khi phân tích và xây dựng lại
giao diện. Các tên `div` dưới đây là tên lớp do người thiết kế đặt,
không khẳng định là tên class thực tế trong mã nguồn website.

### 2. Sơ đồ phân cấp các thẻ DIV

Chỉ sử dụng thẻ `div` để xây dựng cây bố cục, không sử dụng trực tiếp
các thẻ HTML khác làm phần tử chứa.

``` text
div.website-container
│
├── div.header
│   ├── div.header-top
│   │   ├── div.language
│   │   └── div.quick-links
│   └── div.header-main
│       ├── div.logo
│       ├── div.school-name
│       └── div.search-box
│
├── div.navigation
│   ├── div.menu-item
│   ├── div.menu-item
│   ├── div.menu-item
│   └── div.menu-item
│
├── div.banner-section
│   └── div.banner-slider
│       └── div.banner-item
│
├── div.main-content
│   ├── div.news-section
│   │   ├── div.news-featured
│   │   └── div.news-list
│   │       └── div.news-item
│   │
│   ├── div.notice-section
│   │   └── div.notice-item
│   │
│   ├── div.event-section
│   │   └── div.event-item
│   │
│   ├── div.statistics-section
│   │   └── div.statistic-item
│   │
│   ├── div.admission-section
│   ├── div.training-section
│   ├── div.student-section
│   ├── div.academic-units-section
│   ├── div.international-section
│   ├── div.research-section
│   └── div.partners-section
│
└── div.footer
    ├── div.footer-info
    ├── div.footer-links
    └── div.footer-contact
```

### 3. Giải thích cấu trúc lồng nhau

-   `div.website-container`: Phần tử bao ngoài toàn bộ website.
-   `div.header`: Chứa logo, tên trường, ngôn ngữ, liên kết nhanh và tìm
    kiếm.
-   `div.navigation`: Chứa các mục menu điều hướng.
-   `div.banner-section`: Chứa khu vực banner hoặc slider.
-   `div.main-content`: Bao gồm các khu vực nội dung chính như tin tức,
    thông báo, sự kiện, thống kê, tuyển sinh và đào tạo.
-   `div.academic-units-section`: Chứa thông tin các khoa và đơn vị đào
    tạo.
-   `div.research-section`: Chứa nội dung nghiên cứu khoa học.
-   `div.partners-section`: Chứa thông tin và logo đối tác.
-   `div.footer`: Chứa thông tin liên hệ, liên kết và bản quyền.

## II. Phân tích từng thành phần bố cục và tư duy thiết kế Flexbox

Flexbox là phương pháp bố trí các phần tử theo một chiều chính (ngang
hoặc dọc), giúp căn chỉnh, phân chia khoảng cách và sắp xếp nội dung
linh hoạt.

### 1. Header -- Phần đầu trang

**Cấu trúc thành phần:** - Logo trường. - Tên Trường Đại học Thủy lợi. -
Khu vực chọn ngôn ngữ Việt Nam -- English. - Thanh tìm kiếm. - Các liên
kết truy cập nhanh.

**Tư duy Flexbox:** - `display: flex`: Sắp xếp logo, tên trường và tìm
kiếm trên cùng một hàng. - `align-items: center`: Căn giữa các phần tử
theo chiều dọc. - `justify-content: space-between`: Tạo khoảng cách giữa
các nhóm. - `flex-wrap: wrap`: Cho phép các nhóm xuống dòng khi màn hình
nhỏ.

**Kiểu nội dung và phần tử HTML:**

  Nội dung            Phần tử HTML
  ------------------- --------------
  Logo trường         `img`
  Tên trường          `h1`
  Liên kết ngôn ngữ   `a`
  Ô tìm kiếm          `input`
  Nút tìm kiếm        `button`

### 2. Navigation -- Thanh điều hướng

**Cấu trúc thành phần:** - Giới thiệu. - Tin tức. - Tuyển sinh. - Đào
tạo. - Nghiên cứu. - Hợp tác quốc tế. - Sinh viên. - eTLU.

**Tư duy Flexbox:** - `display: flex`: Sắp xếp các mục menu theo hàng
ngang. - `justify-content: space-around` hoặc `space-between`: Phân bố
khoảng cách. - `align-items: center`: Căn giữa các mục. -
`flex-wrap: wrap`: Cho phép menu xuống dòng khi thiếu không gian.

**Kiểu nội dung và phần tử HTML:**

  Nội dung           Phần tử HTML
  ------------------ --------------
  Thanh điều hướng   `nav`
  Danh sách menu     `ul`
  Từng mục menu      `li`
  Đường dẫn          `a`

### 3. Banner -- Khu vực ảnh quảng bá

**Cấu trúc thành phần:** - Khu vực chứa banner. - Các hình ảnh quảng
bá. - Nút chuyển ảnh trái/phải. - Nội dung giới thiệu (nếu có).

**Tư duy Flexbox:** - `display: flex`: Sắp xếp các thành phần trong
banner. - `justify-content: center`: Căn giữa nội dung theo chiều
ngang. - `align-items: center`: Căn giữa theo chiều dọc. -
`overflow: hidden`: Giới hạn phần ảnh hiển thị. - Nếu có nhiều ảnh, có
thể dùng JavaScript để xây dựng slider.

**Kiểu nội dung và phần tử HTML:**

  Nội dung          Phần tử HTML
  ----------------- --------------
  Hình ảnh banner   `img`
  Tiêu đề           `h2`
  Mô tả             `p`
  Nút chuyển ảnh    `button`

### 4. News -- Khu vực tin tức

**Cấu trúc thành phần:** - Tin tức nổi bật. - Danh sách các bài viết. -
Ảnh đại diện bài viết. - Tiêu đề bài viết. - Mô tả ngắn. - Ngày đăng.

**Tư duy Flexbox:** - Chia khu vực thành hai phần: tin nổi bật và danh
sách tin. - Sử dụng `display: flex` để đặt hai phần cạnh nhau. -
`flex: 2` và `flex: 1` có thể dùng để phân chia không gian theo tỷ lệ. -
Các bài viết bên trong sử dụng `flex-direction: column` để xếp ảnh, tiêu
đề và mô tả theo chiều dọc. - Dùng `gap` để tạo khoảng cách giữa các bài
viết.

**Kiểu nội dung và phần tử HTML:**

  Nội dung             Phần tử HTML
  -------------------- --------------
  Tiêu đề khu vực      `h2`
  Ảnh bài viết         `img`
  Tiêu đề bài viết     `h3`
  Mô tả                `p`
  Ngày đăng            `time`
  Đường dẫn bài viết   `a`

### 5. Notice & Event -- Thông báo và sự kiện

**Cấu trúc thành phần:** - Danh sách thông báo. - Các sự kiện sắp diễn
ra. - Ngày tháng tổ chức. - Tiêu đề và nội dung sự kiện.

**Tư duy Flexbox:** - Sử dụng `display: flex` để chia thành hai cột:
thông báo và sự kiện. - `flex-direction: column` để sắp xếp các thông
báo theo chiều dọc. - `gap` để tạo khoảng cách giữa các mục. - Có thể
dùng `justify-content: space-between` để phân bố nội dung.

**Kiểu nội dung và phần tử HTML:**

  Nội dung              Phần tử HTML
  --------------------- --------------
  Tiêu đề khu vực       `h2`
  Danh sách thông báo   `ul`
  Từng thông báo        `li`
  Tiêu đề sự kiện       `h3`
  Ngày tổ chức          `time`
  Đường dẫn chi tiết    `a`

### 6. Statistics -- Khu vực thống kê

**Cấu trúc thành phần:** - Người học. - Đối tác trong và ngoài nước. -
Sinh viên tốt nghiệp có việc làm. - Ngành học. - Giảng viên tiến sĩ.

**Tư duy Flexbox:** - `display: flex`: Sắp xếp các ô thống kê theo hàng
ngang. - `justify-content: space-around`: Phân bố đều. -
`align-items: center`: Căn giữa. - `flex: 1`: Giúp các ô có kích thước
tương đương nhau.

**Kiểu nội dung và phần tử HTML:**

  Nội dung           Phần tử HTML
  ------------------ ------------------
  Tiêu đề khu vực    `h2`
  Số liệu thống kê   `strong`
  Tên chỉ tiêu       `p`
  Biểu tượng         `img` hoặc `svg`

### 7. Admission -- Tuyển sinh, đào tạo và sinh viên

**Cấu trúc thành phần:** - Thông tin tuyển sinh. - Thông tin đào tạo. -
Hoạt động sinh viên. - Thông tin cựu sinh viên.

**Tư duy Flexbox:** - Sử dụng `display: flex` để sắp xếp các nhóm nội
dung. - `flex-direction: row` để bố trí các nhóm theo chiều ngang. -
`flex-direction: column` bên trong từng nhóm. - `gap` để tạo khoảng cách
giữa các nhóm. - `flex-wrap: wrap` để tự động xuống hàng khi màn hình
nhỏ.

**Kiểu nội dung và phần tử HTML:**

  Nội dung              Phần tử HTML
  --------------------- --------------
  Tiêu đề khu vực       `h2`
  Tiêu đề từng nhóm     `h3`
  Ảnh minh họa          `img`
  Mô tả                 `p`
  Danh sách thông tin   `ul`, `li`
  Liên kết              `a`

### 8. Academic Units -- Các đơn vị đào tạo

**Cấu trúc thành phần:** - Các khoa chuyên môn. - Các viện, trung tâm và
đơn vị đào tạo. - Hình ảnh hoặc logo đại diện. - Liên kết tới trang của
từng đơn vị.

**Tư duy Flexbox:** - `display: flex`: Sắp xếp các đơn vị đào tạo. -
`flex-wrap: wrap`: Cho phép các đơn vị tự động xuống dòng. - `gap`: Tạo
khoảng cách. - `flex-basis`: Quy định chiều rộng cơ sở của từng phần tử.

**Kiểu nội dung và phần tử HTML:**

  Nội dung                Phần tử HTML
  ----------------------- --------------
  Tên đơn vị              `h3`
  Hình ảnh                `img`
  Mô tả                   `p`
  Liên kết website khoa   `a`

### 9. International & Research -- Hợp tác quốc tế và nghiên cứu

**Cấu trúc thành phần:** - Tin tức hợp tác quốc tế. - Các hoạt động
nghiên cứu khoa học. - Hội nghị, hội thảo. - Các dự án hợp tác.

**Tư duy Flexbox:** - Sử dụng `display: flex` để chia thành các nhóm nội
dung. - `flex-direction: column` để sắp xếp bài viết. - `gap` để tạo
khoảng cách giữa các bài. - Có thể dùng `flex: 1` để phân chia các khu
vực.

**Kiểu nội dung và phần tử HTML:**

  Nội dung           Phần tử HTML
  ------------------ --------------
  Tiêu đề khu vực    `h2`
  Tiêu đề bài viết   `h3`
  Ảnh bài viết       `img`
  Mô tả              `p`
  Ngày đăng          `time`
  Liên kết           `a`

### 10. Partners -- Mạng lưới đối tác

**Cấu trúc thành phần:** - Tiêu đề mạng lưới đối tác. - Đoạn giới
thiệu. - Các logo đối tác. - Liên kết tới đơn vị liên kết.

**Tư duy Flexbox:** - `display: flex`: Sắp xếp các logo theo hàng
ngang. - `justify-content: space-around`: Phân bố đều. -
`align-items: center`: Căn giữa. - `flex-wrap: wrap`: Cho phép các logo
tự động xuống hàng.

**Kiểu nội dung và phần tử HTML:**

  Nội dung          Phần tử HTML
  ----------------- --------------
  Tiêu đề           `h2`
  Đoạn giới thiệu   `p`
  Logo đối tác      `img`
  Liên kết          `a`

### 11. Footer -- Chân trang

**Cấu trúc thành phần:** - Thông tin trường. - Địa chỉ. - Số điện thoại
và email. - Các liên kết quan trọng. - Thông tin bản quyền.

**Tư duy Flexbox:** - `display: flex`: Chia chân trang thành nhiều
cột. - `justify-content: space-between`: Phân bố các cột. -
`align-items: flex-start`: Căn nội dung từ phía trên. -
`flex-wrap: wrap`: Hỗ trợ thiết bị di động.

**Kiểu nội dung và phần tử HTML:**

  Nội dung             Phần tử HTML
  -------------------- --------------------
  Tên trường           `h2`
  Địa chỉ              `p` hoặc `address`
  Email                `a`
  Số điện thoại        `a`
  Danh sách liên kết   `ul`, `li`, `a`
  Bản quyền            `p`

## III. Tổng hợp tư duy thiết kế Flexbox

  --------------------------------------------------------------------------
  Thuộc tính CSS             Công dụng               Khu vực áp dụng
  -------------------------- ----------------------- -----------------------
  `display: flex`            Kích hoạt Flexbox       Hầu hết các khu vực

  `flex-direction: row`      Sắp xếp ngang           Header, Menu,
                                                     Statistics

  `flex-direction: column`   Sắp xếp dọc             Tin tức, Footer

  `justify-content`          Căn chỉnh theo trục     Header, Menu, Banner
                             chính                   

  `align-items`              Căn chỉnh theo trục phụ Hầu hết các khu vực

  `flex-wrap: wrap`          Cho phép xuống dòng     Đơn vị đào tạo, Đối tác

  `flex: 1`                  Phân chia không gian    Tin tức, các cột nội
                             linh hoạt               dung

  `gap`                      Tạo khoảng cách         Các danh sách, nhóm nội
                                                     dung
  --------------------------------------------------------------------------

### Ví dụ mã CSS minh họa

``` css
/* Bố cục tổng thể */
.website-container {
    width: 100%;
    margin: 0 auto;
}

/* Header */
.header-main {
    display: flex;
    justify-content: space-between;
    align-items: center;
}

/* Navigation */
.navigation {
    display: flex;
    justify-content: space-around;
    align-items: center;
}

/* Tin tức */
.news-section {
    display: flex;
    gap: 20px;
}

.news-featured {
    flex: 2;
}

.news-list {
    flex: 1;
    display: flex;
    flex-direction: column;
    gap: 15px;
}

/* Thống kê */
.statistics-section {
    display: flex;
    justify-content: space-around;
    align-items: center;
}

/* Đơn vị đào tạo */
.academic-units-section {
    display: flex;
    flex-wrap: wrap;
    gap: 20px;
}

/* Footer */
.footer {
    display: flex;
    justify-content: space-between;
    flex-wrap: wrap;
    gap: 20px;
}
```

## IV. Kết luận

Qua việc phân tích website Trường Đại học Thủy lợi, có thể nhận thấy
trang web được tổ chức theo mô hình bố cục nhiều tầng, trong đó mỗi khu
vực đảm nhận một chức năng riêng biệt.

-   **Về cấu trúc:** Sử dụng các thẻ `div` lồng nhau để phân chia
    website thành Header, Navigation, Banner, Main Content và Footer.
-   **Về bố cục:** Sử dụng Flexbox để sắp xếp các thành phần theo hàng
    ngang hoặc cột dọc, căn chỉnh và phân chia không gian.
-   **Về nội dung:** Kết hợp các phần tử HTML như `h1`, `h2`, `p`,
    `img`, `a`, `ul`, `li`, `input`, `button`, `time` để hiển thị nội
    dung phù hợp.
-   **Về giao diện:** Kết hợp CSS Responsive để website hiển thị tốt
    trên máy tính, máy tính bảng và điện thoại.

**Lưu ý quan trọng:** Đề bài yêu cầu chỉ sử dụng `div` để nhận diện cấu
trúc bố cục. Vì vậy, phần cây phân cấp ở mục I chỉ dùng `div`. Các thẻ
HTML ở mục II là những phần tử nội dung dự kiến đặt bên trong các `div`,
không phải các thẻ thay thế cho cấu trúc bố cục.

Flexbox trong bài là phương án phân tích và đề xuất triển khai, không
phải kết quả kiểm tra trực tiếp CSS gốc của website.

**Nguồn tham khảo:** [Trang chủ Trường Đại học Thủy
lợi](https://tlu.edu.vn/).
