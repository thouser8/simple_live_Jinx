# 内置字体说明

本目录的字体来自小米 **MiSans**（简体中文），用于统一 TV 端各设备的中文显示。

| 文件 | 字重 | 用途 |
| --- | --- | --- |
| `MiSans-Regular.ttf` | 400 | 正文、说明文字 |
| `MiSans-Medium.ttf` | 500 | 标题、按钮等加粗文字 |

> 加粗不再使用 MiSans Bold(700)（观感偏重），改用更轻的 Medium(500)；
> `FontWeight.bold`（700）请求会就近匹配到 500，最粗字重即 Medium。

- 裁剪范围：GB2312 全集 + TV 端源码出现的字符 + ASCII / 常用标点 / 全角 / 箭头几何符号。
- 单字重由约 7.5 MB 裁到约 1.6 MB，两个字重合计约 3.3 MB。
- 裁剪方式：`fontTools.subset --text-file=<字符集> --layout-features=kern,liga,vert,vrt2 --no-hinting --desubroutinize`，
  仅删除未用字形，未修改字形外观。
- 许可：MiSans 由小米发布，免费商用、允许作为嵌入式字体随应用分发；
  使用本字体的软件应注明使用了 MiSans 字体。原字体协议包含“不得对字体或其单独组件进行改编或二次开发”，
  本目录仅做子集裁剪（删除未使用字形），未改动字形设计。
