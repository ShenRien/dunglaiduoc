+++
title = 'Hugo Configuration Introduction'
date = 2026-12-22T06:11:08+07:00
draft = true
+++

Cấu hình dự án để sử dụng các tệp, các thư mục và các biến hệ thống.

### Các cài đặt chung và danh mục

Mỗi một khóa cấp cao nhất trong cấu hình của dự án đều là một thiết lập chung hoặc một danh mục cấu hình.

Một thiết lập chung là một giá trị đơn. Một danh mục cấu hình là tập hợp các thiết lập có liên quan với nhau và được lồng bên trong đó.



> Hugo.toml

```toml
baseURL = 'https://example.org/'
locale = 'en-US'
title = 'ABC Widgets, Inc.'
[imaging]
  resampleFilter = 'lanczos'
[params]
  subtitle = 'The Best Widgets on Earth'
```

<!-- Tab links -->

Ở ví dụ trên, **<u>baseURL</u>**, **<u>locale</u>**, và **<u>title</u>** là các cấu hình chung, trong khi **<u>imaging</u>** và **<u>params</u>** là các danh mục cấu hình.

### Các thiết lập mặc định hữu ích

Hugo cung cấp rất nhiều các thiết lập cấu hình, nhưng thường thì các thiết lập mặc định đã đủ dùng. Một dự án mới điển hình chỉ cần định rõ các thiết lập sau:



> hugo.toml

```toml
baseURL = 'https://example.org/'
locale = 'en-US'
title = 'ABC Widgets, Inc.'
```

Chỉ nên định nghĩa các thiết lập nếu có khác biệt so với các thiết lập mặc định. Một tệp cấu hình nhỏ gọn hơn sẽ dễ đọc, dễ hiểu và dễ gỡ lỗi hơn. Hãy giữ cho cấu hình của bạn thật súc tích.

[Cập nhật mới trong v0.167.0](https://github.com/gohugoio/hugo/releases/tag/v0.167.0)

Việc cấu hình dự án là tùy chọn. Nếu không có tệp hoặc thư mục cấu hình, Hugo sẽ sử dụng các giá trị mặc định cho mọi thiết lập. Chẳng hạn, bạn có thể xây dựng một dự án chỉ bao gồm một tệp mẫu `layouts/all.html`.
