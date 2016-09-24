assets 分支

包含项目使用到的信息，包括3057行汉字信息，601行部件信息，以及40个部件信息。

## 整字信息字段

整字的信息保存在表 `zi_info` 中，包含以下字段：

```
CREATE TABLE IF NOT EXISTS `zi_info` (
  `zi` longtext,
  `code` longtext,
  `unit_seq_ch` longtext,
  `unit_seq` longtext,
  `stroke_seq_ch` longtext,
  `stroke_seq` longtext,
  `xml` longtext,
  `rule` longtext,
  `pic` longtext
) ENGINE=InnoDB DEFAULT CHARSET=gb2312;
```

其中：

- zi 标识该汉字，使用简体汉字
- code 该汉字标识符，唯一
- unit_seq_ch 该汉字部件顺序，部件使用中文名表示，部件与部件之间使用“-”分割
- unit_seq 该汉字部件顺序，部件使用部件id来标识，部件与部件之间使用“-”分割
- stroke_seq_ch 该汉字笔画顺序，笔画使用中文表示，笔画与笔画之间使用“-”分割
- stroke_seq 该汉字笔画顺序，笔画使用笔画id来标识，笔画与笔画之间使用“-”分割
- xml 该汉字的具体信息包括点集，使用xml保存，具体字段下文解释
- rule 汉字规则，暂无
- pic 该汉字的动画id，暂无

举例：

| zi  |  code  |  unit_seq_ch | unit_seq | stroke_seq_ch | stroke_seq | xml | rule | pic |
|-----|--------|--------------|----------|---------------|------------|-----|-------|----|
| 啊 | B0A1 | 口字-耳刀旁-可字- | 230010-220022-250062- | 竖-横折（折直）-横-横撇弯钩-竖-横-竖-横折（折直）-横-竖钩- | 110003-110018-110007-110027-110003-110007-110003... |  <item name="啊" stroke_seq_id="110003-110018-1100...|  | | 

### 汉字 XML 字段信息解释


## 