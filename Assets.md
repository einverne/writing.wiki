assets 分支 https://github.com/einverne/writing/tree/assets

包含项目使用到的信息，包括3057行汉字信息，601行部件信息，以及40个部件信息。

## 整字信息字段

整字的信息保存在表 `zi_info` ，该表中包含常用3057个汉字，包含以下字段：

```
CREATE TABLE IF NOT EXISTS `zi_info` (
  `zi` text,
  `code` text,
  `unit_seq_ch` text,
  `unit_seq` text,
  `stroke_seq_ch` text,
  `stroke_seq` text,
  `xml` longtext
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```

其中：

- zi 标识该汉字，使用简体汉字
- code 该汉字标识符，唯一
- unit_seq_ch 该汉字部件顺序，部件使用中文名表示，部件与部件之间使用“-”分割
- unit_seq 该汉字部件顺序，部件使用部件id来标识，部件与部件之间使用“-”分割
- stroke_seq_ch 该汉字笔画顺序，笔画使用中文表示，笔画与笔画之间使用“-”分割
- stroke_seq 该汉字笔画顺序，笔画使用笔画id来标识，笔画与笔画之间使用“-”分割
- xml 该汉字的具体信息包括点集，使用xml保存，具体字段下文解释

举例：

| zi  |  code  |  unit_seq_ch | unit_seq | stroke_seq_ch | stroke_seq | xml | 
|-----|--------|--------------|----------|---------------|------------|-----| 
| 啊 | B0A1 | 口字-耳刀旁-可字- | 230010-220022-250062- | 竖-横折（折直）-横-横撇弯钩-竖-横-竖-横折（折直）-横-竖钩- | 110003-110018-110007-110027-110003-110007-110003... |  <item name="啊" stroke_seq_id="110003-110018-1100...|  

### 汉字 XML 字段信息解释

以“艾”字举例：


## 部件信息

部件信息保存在 `unit_info` 表中，该表包含601行部件信息，具体字段定义如下：

```
CREATE TABLE IF NOT EXISTS `unit_info` (
  `id` int(11) NOT NULL,
  `code` longtext,
  `name` longtext,
  `sample` longtext,
  `seq_ch` longtext,
  `seq` longtext,
  `zi_include` longtext,
  `xml` longtext
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```

其中：

- id 表示部件id
- code 表示部件标识符
- name 表示部件的名字
- sample 包含该部件的简单例子
- seq_ch 组成该部件的笔画笔段组成，中文表示，笔段与笔段之间使用“-”分割
- seq 组成该部件的笔画组成序列，使用id来标识，笔段与笔段之间使用“-”分割
- zi_include 包含该部件的汉字， 比 sample 多，字与字之间使用“-”分割
- xml 部件的详细信息

## 笔画信息

部件信息保存在 `zi_info` 表中，该表包含40个笔画信息，具体字段定义如下：

```
CREATE TABLE IF NOT EXISTS `stroke_info` (
  `id` int(10) NOT NULL,
  `code` longtext,
  `name` longtext,
  `sample` longtext,
  `unit_include` longtext,
  `xml` longtext,
  `bdnum` int(11) DEFAULT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```

其中：

- id 标识该笔画id
- code 表示该笔画唯一
- name 该笔画的中文名字
- sample 包含该笔画的样例汉字
- unit_include 包含该笔画的部件，部件id组成，使用“-”分割
- xml 笔画的xml信息
- bdnum 数字，包含该笔画的笔段数量，例如横折，有两个笔段

