# Petpet 模板开发指南

本文件适用于整个 `petpet-templates` 仓库。这里的“新建项目”指新增一个表情模板目录，不是创建新的插件或 Gradle 工程。`../petpet` 是插件、渲染核心和服务端项目；本仓库负责模板配置、图片和字体资源。

**默认规则：除非用户明确要求旧版格式或旧版兼容，新建模板一律使用新版 `template.json`。未指定版本即视为要求新版，无需再次确认。**

## 依据与优先级

整理日期：2026-09-05。已阅读本仓库 README、实际模板、索引构建工具，并核对相邻 `../petpet/docs` 和相关渲染源码。

- 上游入口：[自定义模板](https://github.com/Dituon/petpet#自定义模板)。
- 新版标准：[template](https://github.com/Dituon/petpet/blob/master/docs/template/index.md)，本地 `../petpet/docs/template/` 下包含 image、text、length、filter、background、metadata、types 文档。
- 旧版标准：[old_tmplate](https://github.com/Dituon/petpet/blob/master/docs/old_tmplate/index.md)。注意上游目录名就是 `old_tmplate`。
- 调试接口：`../petpet/httpserver/README.md`；脚本入口：`../petpet/docs/script/index.md`。

遇到文档、旧模板和实际行为不一致时，以目标运行版本的解析器与实际渲染结果为准。以下已注明本地源码确认的差异；不要将示例中的版本号当作所有部署都支持的版本。

## 仓库布局与格式选择

| 路径 | 用途与操作规则 |
| --- | --- |
| `templates/<id>/` | 可加载、被索引的模板；目录名就是模板 ID |
| `templates/fonts/` | 共享字体；配置中写字体族名称，不是字体文件路径 |
| `templates-origin/` | 原始素材/旧配置参考；当前构建器不会扫描这里发布模板 |
| `tools/index-builder/` | Node/TypeScript 索引生成工具 |
| `index.json`、`index.map.json` | 旧版索引，只收录带 `data.json` 的模板 |
| `petpet-index.json` | 新版索引，包含模板元数据、资源 MD5、大小和字体信息 |

新增模板默认使用新版 `template.json`，只有用户明确要求旧版格式或旧版兼容时才使用 `data.json`。不能因仓库旧模板较多、参考素材附带 `data.json` 或旧版编辑器方便而自行选择旧版；参考旧模板制作新模板时，应转换为新版规则。旧版章节仅供明确要求旧版或维护已有旧模板时参考；修改已有旧模板可沿用原格式，除非任务要求迁移。仅在声明式模板无法表达逻辑时使用 `main.js`。

当前新版索引器的识别优先级为 `main.js` → `template.json` → `data.json`。新目录只放一种入口，避免配置被更高优先级文件遮蔽。脚本文档尚未完整，开发脚本前另读 `../petpet/service/src/test/resources/test-templates/script-test/types.d.ts` 和仓库内两个 `index-*` 脚本示例；不要假定运行环境是浏览器或 Node.js。

## 新建模板的工作流程

1. 明确模板 ID、别名、静图/动图、输入头像数量及角色、可替换文字、目标插件版本。建议 ID 使用简短小写英文、数字、下划线或连字符；先搜索 ID 与别名是否冲突。
2. 选择相近模板参考，确认使用矩形缩放还是四点变形，先完成一帧，再扩展动画。不要直接复制无关效果和元数据。
3. 整理素材：确定最终画布宽高 W、H，动图帧数 N、帧间隔、循环衔接；将动图拆为合成后的完整帧，保持相同尺寸。帧文件连续命名为 `0.png` 至 `N-1.png`。
4. 测量每帧替换区域，记录帧号、坐标、角度、透明度和遮挡关系。坐标必须对应最终素材像素尺寸；缩放素材后同步缩放全部坐标。
5. 在 `templates/<id>/` 创建配置与实际引用资源。先配置画布和输入图，再加前景遮罩、文字和效果。
6. 校验 JSON、资源路径、帧编号、变量依赖与字段类型；用目标 Petpet 渲染验证。调整到头像贴合、遮挡正确、文字可读、动画无跳变。
7. 按需要重新生成索引，检查变更范围；交付时说明输入方式、模板路径、预览和验证结果。未运行渲染时必须明确说明，不能仅凭 JSON 能解析就称效果验证通过。

## 素材组织与图层

建议新版目录：

```text
templates/my-template/
  template.json
  background.png       # 可选静态底图
  frames/              # 可选前景动画序列
    0.png
    1.png
    2.png
```

资源使用相对路径，如 `./background.png`、`./frames`。新版支持图片、GIF 和图像序列目录；`src` 是图像默认资源 `default` 的别名。`key: "to"` 表示使用输入图像映射中的 `to`；机器人中常见 `from`、`to`、`group`、`bot`，实际可用键以插件输入适配为准。

`elements` 按顺序叠加，后面的覆盖前面的。典型顺序是底图 → 用户头像 → 手、头发等前景遮罩 → 文字。需要露出头像的位置，前景必须透明；完全不透明的底图放在头像后面会把头像盖住。

`type: "background"` 元素最多一个，它会接管画布配置并按背景资源限制帧数。仅为了叠加图片时用普通 `image` 元素，并显式设置 `canvas`，不要误把遮罩写成 `background`。

源码 `LocalImageResource.getDirectoryFrameFileList` 按数字文件名加载序列，不按文件名字典序排列。连续从 0 编号最稳妥；不要依赖缺帧补齐行为。旧版目录中的 PNG 可能被当成背景或随机静图，不要放入额外的预览 PNG。新版预览也应避免混入被 `src` 引用的数字帧序列。

## 坐标书写与测量

### 矩形 XYWH

画布左上角是 `(0, 0)`，x 向右、y 向下，默认单位为像素。

新版：`"coords": [x, y, width, height]`。

旧版：`"posType": "ZOOM", "pos": [x, y, width, height]`。

例如替换区域左上角 `(65,128)`、右下角 `(142,200)`，应写 `[65,128,77,72]`，最后两项是宽高，不是右下角坐标。用图像编辑器按原始像素尺寸读取边界；若预览缩放为原图的 s 倍，读取的预览坐标要除以 s。

新版尺寸表达式：

| 写法 | 含义 |
| --- | --- |
| `100` / `"100px"` | 100 像素 |
| `"50vw"` / `"50vh"` | 画布宽度/高度的一半 |
| `"100cw"` / `"100ch"` | 当前内容的宽度/高度，受所在处理阶段影响 |
| `"to_width"`、`"to_height"`、`"to_length"` | 输入键对应的尺寸与帧长度 |
| `"element_0_width"`、`"cover_height"` | 元素索引或显式 `id: "cover"` 对应的变量 |
| `"50vw - 60px"` | 动态运算，也支持 `calc(...)` 形式 |

例如 `["50vw - 60px", "50vh - 60px", 120, 120]` 将 120×120 的头像居中。普通 Length 不应随意使用 `%`；百分比主要用于支持 Percentage Length 的偏移、裁切和圆角字段。画布与元素的变量依赖不能循环，例如画布宽依赖某元素，而该元素宽又是 `100vw`。

### 四点 Deform

新版由坐标结构识别，旧版需设置 `posType: "DEFORM"`：

```json
[[0, 0], [10, 100], [110, 90], [100, 5], [200, 80]]
```

五项依次是 **左上、左下、右下、右上、锚点**。前四项为相对锚点的偏移，锚点是整块图像的位置，不是旋转中心。上例实际四角为 `(200,80)`、`(210,180)`、`(310,170)`、`(300,85)`。

测量步骤：按上述顺序读取四个实际目标点 P；选择锚点 A（常用四点包围盒左上角）；将每个点写为 `P-A`，最后附 A。也可写四个绝对坐标并使用锚点 `[0,0]`。不要把绝对四角再叠加非零锚点，造成整体偏移；四角不能交叉或退化成直线。

动画四点坐标再增加一层帧数组：`[帧0的五点数组, 帧1的五点数组, ...]`。新版锚点语义已对照 `ImageDeformer.toAbsoluteCoords` 和 `AvatarP4AFrame` 绘制代码确认。变形模式的 fit、圆角等行为不能假定与矩形模式完全相同；复杂组合必须实测。

### 裁切与适应

- `crop: [x1,y1,x2,y2]` 是源图裁切边界，最后两项是终点，与 XYWH 不同。`[w,h]` 可简写从原点开始的裁切；多边形裁切及其数组层级另查 image 文档与解析器。
- `fit: "fill"` 拉伸到目标框，可能变形；`"contain"` 保持比例完整显示，可能留空；`"cover"` 保持比例填满并裁掉超出部分。
- `position: "center center"` 控制适应后的对齐偏移；`origin: "center"` 控制旋转中心，两者不能混用。
- 旧版使用大写 `FILL`、`CONTAIN`、`COVER`，裁切单位由 `cropType: "PIXEL"` 或 `"PERCENT"` 决定。

## 新版配置示例

以下是不依赖模板图片的静图配置，可保存为 `templates/my-template/template.json`。调用时提供 `image.to`，可选提供 `text.to`：

```json
{
  "type": "image",
  "metadata": {
    "api_version": 100,
    "template_version": 1,
    "alias": ["示例头像"],
    "desc": "圆形头像与昵称",
    "in_random_list": false
  },
  "canvas": {
    "width": 320,
    "height": 360,
    "color": "#ffffff"
  },
  "elements": [
    {
      "type": "image",
      "key": "to",
      "coords": [40, 20, 240, 240],
      "fit": "cover",
      "border_radius": "50%"
    },
    {
      "type": "text",
      "text": "${to:-示例昵称}",
      "coords": [160, 300, 280],
      "align": "center",
      "baseline": "middle",
      "wrap": "zoom",
      "min_size": 12,
      "max_size": 32,
      "color": "#191919"
    }
  ]
}
```

基础字段使用小写类型 `image`、`gif`，JSON 必须是严格 JSON（双引号、无注释、无尾逗号），不要直接复制文档的 JSONC 注释。

元数据可以增加真实 `author`、`tags` 和存在的 `preview` 路径。每次发布模板更新递增 `template_version`。`api_version` 取所用功能的最低支持版本并实际确认；本地核心 `GlobalContext.API_VERSION` 为 102，索引器脚本的模拟 runtime 为 101，两者不能混为一谈。`flick` 的 `swing_twist` 实例声明 API 102。

兼容差异：本地 `Metadata.kt` 使用 `desc`，文档 metadata 表中的 `description` 不对应当前字段。`api_version`、`template_version`、`in_random_list` 等有明确 snake_case 别名，也支持对应 camelCase；新模板保持统一写法，不要同时填写同一字段的两种名称。

## 动画与效果

设置 `type: "gif"`、`canvas.length: N`、`delay: 毫秒`。也可设置 `fps`；同时提供时 `delay` 优先。近似时长为 `N × delay`，GIF 编码的时间精度可能导致取整。

以下示例需先准备三张相同尺寸的 `frames/0.png` 至 `frames/2.png` 前景图，其中头像区域应透明：

```json
{
  "type": "gif",
  "canvas": { "width": 200, "height": 200, "length": 3 },
  "delay": 60,
  "elements": [
    {
      "type": "image",
      "key": "to",
      "coords": [[40, 40, 120, 120], [35, 60, 130, 100], [40, 40, 120, 120]],
      "fit": "cover",
      "border_radius": "50%",
      "angle": [0, 5, 0]
    },
    {
      "type": "image",
      "src": "./frames",
      "coords": [0, 0, 200, 200]
    }
  ]
}
```

每个 coords 子数组是一帧；angle、opacity 等可用逐帧数组。普通属性数组不是自动插值关键帧：本地 `ElementFrame` 使用取模循环，短数组会重复。精确对齐时显式给齐 N 帧，静态属性用单值；不要用空数组作为动画。

`start`、`end` 控制元素生效的帧范围，索引从 0 开始，文档中 `end: -1` 表示末尾。分段动画应检查边界帧与实际属性索引，不要假定 start 后一定从属性数组第一项重新开始。`canvas.reverse` 倒放输出，图像元素 `reverse` 倒放该输入的帧序列；支持程度需核对目标版本。

| 目标效果 | 新版写法/规则 |
| --- | --- |
| 位移、挤压、抖动 | 每帧改变 coords 的 x/y/w/h；关键姿态逐帧测量，中间帧可先计算再人工调整 |
| 倾斜 | `angle`，顺时针、单位度；用 `origin` 选旋转中心 |
| 连续旋转 | `rotate: true` 或 `"linear"`、`"ease-in-out"`；详细参数见 image 文档 |
| 渐隐 | `opacity` 在 0 到 1 内，可用数组 |
| 圆形头像 | 正方形目标框配 `border_radius: "50%"`；非正方形不能保证正圆 |
| 水平/垂直翻转 | `filter: [{"type":"mirror"}]` / `[{"type":"flip"}]` |
| 灰度/二值化 | `gray` / `binarize` 滤镜 |
| 模糊 | `filter: [{"type":"blur","radius":5}]` |
| 漩涡 | `swirl`：radius、angle、x、y；中心 x/y 通常为 0～1 比例，angle 不应当作图像 angle 的度数照搬 |
| 膨胀/收缩 | `bulge`：strength 为 -1～1，负数收缩 |
| 色彩与纹理 | `hsb`、`contrast`、`noise`、`halftone`、`dot_screen`、`oil` 等，先查 filter 文档参数 |

滤镜动画将数组放到滤镜参数内部，例如 `"filter": [{"type":"swirl","angle":[0,1.2,2.4]}]`，不是每帧一组嵌套 filter 数组。Java 与前端实现可能存在效果差异。`mirage` 依赖 Alpha，不用于 GIF。

颜色推荐 `#RRGGBB` 或 `#RRGGBBAA`。已核对 `fields/Color.kt`：省略 Alpha 是不透明，`#ffffff00` 才是全透明；上游 types 文档将 `#fff` 展开成 `#ffffff00` 的描述有误，不要照抄。

## 文字规则

新版文本使用 `type: "text"`、`text`、`coords: [x,y,max_width]`；不限制宽度时可只写 `[x,y]`。x/y 是对齐基准点，受 `align: left/center/right` 与 `baseline: top/middle/bottom` 影响。

- 变量：`${to}`、`${to:-默认昵称}`；编号输入可参考 `${0:-默认内容}`。输入文本键与图片键分属不同映射。
- `wrap: "break"` 自动换行；`"zoom"` 在限定宽度中缩放，使用 `min_size`、`max_size`；`"none"` 不换行。
- 字体名写 `font`，字号写 `size`；描边使用 `stroke_color`、`stroke_size`，样式用 `plain/bold/italic/bold_italic`。
- 使用仓库字体或确认部署环境中的字体，验证中文、长昵称、空文本和多行文本，避免缺字方框与裁切。索引构建不会证明字体实际渲染正确。

## 旧版 data.json 的对应规则

旧版参考 `templates/petpet/data.json`。例如配套三张 `0.png`～`2.png` 的摸头前景：

```json
{
  "type": "GIF",
  "avatar": [
    {
      "type": "TO",
      "posType": "ZOOM",
      "pos": [[40, 40, 120, 120], [35, 60, 130, 100], [40, 40, 120, 120]],
      "round": true,
      "avatarOnTop": false
    }
  ],
  "text": [],
  "delay": 60,
  "alias": ["示例摸头"]
}
```

| 内容 | 旧版规则 |
| --- | --- |
| 输出类型 | `IMG` / `GIF`，大写；IMG 目录多张 PNG 会作为随机静图候选 |
| 输入头像 | `avatar[].type` 使用 `FROM` / `TO` / `GROUP` / `BOT` / `RANDOM`，是否提供取决于运行端 |
| 坐标 | `pos`，静态矩形可一维，动画矩形二维；变形为五点数组，动画再加一层 |
| 遮挡 | `avatarOnTop: false` 头像在背景之下，前景露出区域必须透明 |
| 圆形/旋转 | `round`、`angle`、`rotate`；origin 为 `DEFAULT`（左上角）或 `CENTER` |
| 风格 | `style: ["MIRROR","FLIP","GRAY","BINARIZATION"]` 按需选择，不是全都启用 |
| 滤镜 | 名称大写，例如 `SWIRL`、`BLUR`，参数见旧版 filter 文档 |
| 动态尺寸 | 头像 pos 中 `width` / `height` 指原图；background 中可用 `avatar0Width` / `avatar0Height` 等 |
| 动态画布 | `background: {"size":[200,200],"length":3,"color":"#ffffff"}` |
| 文字 | `text[].pos`、`$from`、`$to`、`$group`、`$txt1[默认值]`；描边字段是 `strokeColor` / `strokeSize` |

新版 `elements/coords/key`、`${...}` 和旧版 `avatar/pos/type`、`$txt1[...]` 不可直接混写。旧版在线编辑器对应 data.json；前端预览不能代替目标 Java 插件验收。

## 验证与索引生成

新增模板至少检查以下项目：

1. 配置能按严格 JSON 解析，所有资源实际存在；序列从 0 连续编号，宽高一致，帧数组与 N 对齐。
2. 提供方形、横图、竖图输入，检查 cover/contain、圆角、旋转、变形和边缘遮挡。动画检查首帧、末帧、姿态转折、生效区间边界及循环接缝。
3. 提供中文长文本与缺省文本，检查字体、对齐、换行、描边。确认别名能触发、元数据版本正确。
4. 用目标运行版本真正输出 PNG/GIF，检查尺寸、帧数、时长和文件体积，保留预览到临时输出目录，避免混入帧目录。

可用已有 Petpet HTTP Server 调试：将其 `template_path` 指向本仓库 `templates`，`font_path` 指向 `templates/fonts`，确认加载了最新配置。`GET /` 查看模板列表，`POST /generate` 输入如下 JSON（替换示例图片地址为可访问测试图）：

```json
{
  "id": "my-template",
  "image": { "to": "https://example.com/avatar.png" },
  "text": { "to": "测试昵称" }
}
```

接口默认端口为 2333，响应是图像内容；也支持 multipart/form-data 上传本地图片，字段名为 `to`，详见本地 httpserver README。若服务未启动或未安装，报告未完成渲染验证，不要把索引构建当作渲染测试。

需要更新分发索引时，在 **tools/index-builder 工作目录**执行：

```powershell
Set-Location tools/index-builder
npm ci
npm start
```

脚本配置使用相对当前工作目录的 `basePath: "../../"`，不能在仓库根目录直接调用 main.ts。工具会生成根目录三个索引；不要手工维护 MD5、资源大小或新旧模板清单。只有文档修改时无需安装依赖、构建索引。

`.github/workflows` 已配置 main 分支 push 自动构建索引；另有模板同步工作流。修改模板不代表需要调整这些工作流。当前构建器会将模板目录内所有文件计入资源清单，所以不要夹带临时文件或无关素材；它还会执行脚本模板的注册代码，不只是读取 JSON。

本仓库 `tools/half-frames.js` 会删除奇数帧、重命名素材，只处理第一个头像的部分坐标，并打印结果，不能作为通用无损优化工具直接运行。减少帧数时同步修改所有图层的帧数组、素材、范围和 delay（每隔一帧采样通常需增大 delay 才能保持时长），然后重新渲染。

## 可参考的现有模板与交付要求

- `templates/yoshipoint/template.json`：固定画布、头像与前景叠加。
- `templates/hello/template.json`：五帧素材、contain、图层顺序。
- `templates/control/template.json`：动态尺寸表达式、逐帧抖动。
- `templates/flick/template.json`：start/end 分段、API 102 滤镜。
- `templates/ask/template.json`：文字变量、元素尺寸引用；复制前核对目标解析器支持的语法。
- `templates/petpet/data.json`：旧版逐帧矩形、圆形头像和前景遮挡。

交付前检查 diff，只保留任务相关模板、素材与必要索引。说明模板 ID/别名、输入键、采用的坐标及效果、实际验证结果；任何尚未验证的运行版本或视觉效果都应明确标注。新增模板通常只修改本仓库；需要修改 `../petpet` 渲染实现时应单独说明原因。
