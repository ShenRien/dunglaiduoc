+++
title = 'Hugo Configuration Introduction'
date = 2026-12-22T06:11:08+07:00
draft = true
+++

# Hugo Configuration -Introduction

## Cấu hình dự án để sử dụng các tệp, các thư mục và các biến hệ thống.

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

### Tệp cấu hình

Tạo một tệp cấu hình dự án tại mục gốc của thư mục dự án, đặt tên là ```hugo.toml```, ```hugo.yaml```, hoặc ```hugo.json``` , theo đúng thú tự ưu tiên đó ```(toml > yaml > json)```.

```text
my-project/
└── hugo.toml
```

Ví dụ, Cấu hình này chỉ định ba thiếp lập chung và hai tham số tùy chỉnh:

> hugo.toml

```toml
baseURL = 'https://example.org/'
locale = 'en-US'
title = 'ABC Widgets, Inc.'
[params]
  subtitle = 'The Best Widgets on Earth'
    [params.contact]
        email = 'info@example.org'
        phone = '+1 202-555-1212'
```

Để sử dụng một tệp cấu hình khác khi đang build dự án, dùng cờ ```--config```:

```
hugo build --config other.toml
```

Để gộp hai hay nhiều file cấu hình lại với nhau, liệt kê chúng và ngăn tách bằng dấu phẩy. Hugo tải các tệp từ trái sang phải, và bỏ qua bất kỳ tệp nào không tồn tại và không đưa ra thông báo lỗi.

```
hugo build --config a.toml,b.yaml,c.json
```

Mỗi tệp sẽ ghi đè đệ quy lên các khóa bị trùng với các khóa của các tệp trước đó. Trong trường hợp có khóa bị xung đột, giá trị từ tệp được liệt kê sau cùng sẽ được ưu tiên áp dụng.

Xem thêm các thông số kỹ thuật của mỗi định dạng tệp: [TOML](https://toml.io/en/latest), [YAML](https://yaml.org/spec/), và [JSON](https://datatracker.ietf.org/doc/html/rfc7159).

### Thư mục Cấu hình

Thay vì một tệp cấu hình cho dự án, chia cấu hình của bạn ra theo biến môi trường, cấu hình danh mục, và ngôn ngữ. Hugo tải thư mục **\_default** trước tiên, sau đó đến thư mục biến môi trường hiện tại, và nếu có một khóa đột, giá trị của khóa trong thư mục biến môi trường đặc thù sẽ được ưu tiên. Ví dụ:

```text
my-project/
└── config/
    ├── _default/
    │   ├── hugo.toml
    │   ├── menus.en.toml
    │   ├── menus.de.toml
    │   └── params.toml
    └── production/
        └── params.toml
```

Nếu trong dự án của bạn cũng có một tệp cấu hình tại gốc của thư mục dự án, Hugo tải tệp đó trước, và nếu có một khóa xung đột, giá trị từ thư mục cấu hình được ưu tiên.

Các danh mục cấu hình là [`HTTPCache`](https://gohugo.io/configuration/http-cache/), [`build`](https://gohugo.io/configuration/build/), [`caches`](https://gohugo.io/configuration/caches/), [`cascade`](https://gohugo.io/configuration/cascade/), [`contentTypes`](https://gohugo.io/configuration/content-types/), [`deployment`](https://gohugo.io/configuration/deployment/), [`frontmatter`](https://gohugo.io/configuration/front-matter/), [`imaging`](https://gohugo.io/configuration/imaging/), [`languages`](https://gohugo.io/configuration/languages/), [`markup`](https://gohugo.io/configuration/markup/), [`mediaTypes`](https://gohugo.io/configuration/media-types/), [`menus`](https://gohugo.io/configuration/menus/), [`minify`](https://gohugo.io/configuration/minify/), [`module`](https://gohugo.io/configuration/module/), [`outputFormats`](https://gohugo.io/configuration/output-formats/), [`outputs`](https://gohugo.io/configuration/outputs/), [`page`](https://gohugo.io/configuration/page/), [`pagination`](https://gohugo.io/configuration/pagination/), [`params`](https://gohugo.io/configuration/params/), [`permalinks`](https://gohugo.io/configuration/permalinks/), [`privacy`](https://gohugo.io/configuration/privacy/), [`related`](https://gohugo.io/configuration/related-content/), [`roles`](https://gohugo.io/configuration/roles/), [`search`](https://gohugo.io/configuration/search/), [`security`](https://gohugo.io/configuration/security/), [`segments`](https://gohugo.io/configuration/segments/), [`server`](https://gohugo.io/configuration/server/), [`services`](https://gohugo.io/configuration/services/), [`sitemap`](https://gohugo.io/configuration/sitemap/), [`taxonomies`](https://gohugo.io/configuration/taxonomies/), [`uglyURLs`](https://gohugo.io/configuration/ugly-urls/), và [`versions`](https://gohugo.io/configuration/versions/).

### Bỏ qua hoặc thêm một danh mục

[Cập nhật mới trong v0.162.0](https://github.com/gohugoio/hugo/releases/tag/v0.162.0)

Khi chia cấu hình theo cấu hình danh mục, bạn có thể bỏ qua hoặc thêm tên danh mục trong tệp thành phần. Ví dụ, các khai báo sau là tương đương nhau:

> config/_default/hugo.toml

```
[params]
    foo = 'bar'
```

> config/_default/params.toml

```
foo = 'bar'
```



Điều này cũng được áp dụng với các khóa có các giá trị là các bản đồ lát cắt, chẳng hạn như `menus`. Ví dụ, các khai báo sau là tương đương nhau:

> config/_default/menus.toml

```
[[main]]
    name = 'Home'
    pageRef = '/'
    weight = 10
```

> config/_default/menus.toml

```
[menus]
    [[menus.main]]
        name = 'Home'
        pageRef = '/'
        weight = 10
```

Với các khóa kiểu lát cắt thuần như `cascade` và `permalinks`, luôn thêm tên danh mục. Ví dụ:

> config/_default/cascade.toml

```
[[cascade]]
    [cascade.params]
        color = 'red'
    [cascade.target]
        parh = '/articles/**'
```

> Note:
>
> Hugo chỉ giải mã danh mục khi nó là khóa duy nhất trong tệp và khớp với tên cơ sở của tệp.
