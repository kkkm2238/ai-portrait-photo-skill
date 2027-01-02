# AI写真 Skill

| 钢桥围巾正脸 | 钢桥围巾回头 | 黑羽毛珍珠 | 清晨窗光 | 烛光暗调 | 冬日胶片 |
|---|---|---|---|---|---|
| ![钢桥围巾正脸](examples/white-halter.jpg) | ![钢桥围巾回头](examples/sapphire.jpg) | ![黑羽毛](examples/black-feather.jpg) | ![清晨窗光](examples/morning-window.jpg) | ![烛光](examples/candlelight.jpg) | ![冬日胶片](examples/winter-film.jpg) |

## 写真是什么
一个人、一套光、一个机位，拍出一组照片。穿搭和场景不重要，重要的是怎么拍、光怎么打、皮肤和头发什么质感。

## 怎么用
1. `prompts/` 里选一套写真提示词
2. 带自己的脸部参考图锁脸，文字锁不住脸
3. 粘贴提示词生成，姿势逐张已锁定

## 写真套装
### 棚拍特写
黑羽毛珍珠极近特写 / 红摇粒绒杂志棚拍 / 蓝宝石棚拍 / 白高领挂脖珍珠 / 灰毛强闪光 / 异域编发 / 棕色近景特写 / 烛光暗调电影写真 / 冬日胶片围巾特写 / 白背心水光棚拍 / 聚光灯毛外套 / 花影风铃花 / 山茶冬阳 / 黑长直浅灰棚拍
### 日光写真
清晨窗光 / 青发箍橘子梦核 / 海边白衬衫胶片 / 柏油路面正午光 / seojimin日光 / 蓝天 / 海边日落 / 冬日自然光围巾 / 灰毛衣丸子头自拍 / 黑翻领套装

## 拍摄与光感
- **机位**：极近特写脸填满画面 / 前置自拍近脸轻广角 / 第三人称正式半身不要自拍臂 / 对角构图前景虚化
- **光源**：暖金侧光 / 清晨侧窗强光半脸亮 / 强直闪黑背景 / 棚拍柔光+轮廓光 / 正午硬光光斑过曝 / 冷白前置光
- **光写三件事**：从哪来、打在哪、影子什么样。只写"氛围感"模型就给平光
- **皮肤**：细腻水光、毛孔绒毛、亮部通透、暗部有细节，不要磨皮塑料
- **头发**：碎发飞发在光里发亮，每套锁定直发/波浪/盘发
- **氛围**：胶片颗粒、柔焦光晕、低饱和、色调纪律

## 方法
1. **锁脸**：三张参考图，只用这三张，不混脸型，不拿生成图当参考
2. **每套一个成立点**：靠光成立，不靠穿搭
3. **动作骨架**：拆到手放哪、头往哪偏，不写形容词
4. **放大检查**：手、耳环、发型、镜子倒影，缩略图不算数

完整规矩见 `SKILL.md`，69套提示词在 `prompts/`。

- 90年代秀场反转片：`prompts/nineties-runway-three-prompt-en-20261228.md`，示例 `examples/nineties-runway.jpg`

- 韩系树荫自然光写真：`prompts/tree-shade-korean-four-prompt-en-20261228.md`，示例 `examples/tree-shade.jpg`

- 黑白胶片人像：`prompts/bw-avantgarde-four-prompt-en-20261228.md`，示例 `examples/bw-avantgarde.jpg`

- 冬夜雪景：`prompts/winter-snow-night-four-prompt-en-20261228.md`，示例 `examples/winter-snow-night.jpg`

- 枯草旷野胶片：`prompts/grassland-film-four-prompt-en-20261228.md`，示例 `examples/grassland-film.jpg`

- 雏菊花田五图：`prompts/daisy-field-five-prompt-en-20261230.md`，示例 `examples/daisy-field.jpg`

- 过期胶片草原五图：`prompts/expired-film-grassland-five-prompt-en-20261230.md`，示例 `examples/expired-film-grassland.jpg`

- 深青杂志四图：`prompts/deep-teal-magazine-four-prompt-en-20261230.md`，示例 `examples/deep-teal-magazine.jpg`

- 藤叶影四图：`prompts/ivy-leaf-shadow-four-prompt-en-20261230.md`，示例 `examples/ivy-leaf-shadow.jpg`

- 雾感百合树林五图：`prompts/misty-lily-forest-five-prompt-en-20261230.md`，示例 `examples/misty-lily-forest.jpg`

- 冬日楼梯间灰蓝围巾四图：`prompts/winter-stairwell-scarf-four-prompt-en-20261230.md`，示例 `examples/winter-stairwell-scarf.jpg`
- 海边日出胶片五图（暗屋门框/眼睛特写/宽画幅回头/木船后/正面分界光）：`prompts/seaside-sunrise-film-five-prompt-en-20261230.md`，例图 `examples/seaside-sunrise-film.jpg`
- 枯绣球秋日四图（趴草地/倒脸仰躺/花丛推枝/俯拍躺草叶）：`prompts/dried-hydrangea-autumn-four-prompt-en-20261231.md`，例图 `examples/dried-hydrangea-autumn.jpg`
- 金合欢奶油黄光晕四图（仰躺草地/靠手臂挡眼/正脸抬眼/逆光侧脸）：`prompts/mimosa-cream-halo-four-prompt-en-20261231.md`，例图 `examples/mimosa-cream-halo.jpg`
- 绿荫碎花裙四图（叶影闭眼/大叶子遮眼/蹲着捏野花/枫叶高机位）：`prompts/green-shade-floral-four-prompt-en-20261231.md`，例图 `examples/green-shade-floral.jpg`
- 雪地条纹高领五图（逆光回头/趴雪堆侧脸/趴雪堆正脸/太阳星芒侧脸/低头碎雪特写）：`prompts/snow-striped-turtleneck-five-prompt-en-20261231.md`，例图 `examples/snow-striped-turtleneck.jpg`
- 雾灰紫棚拍蓝灰针织五图（完全正面/趴桌交叠小臂/双手握发/趴桌枕小臂/坐桌边扶脸）：`prompts/misty-lilac-blue-knit-five-prompt-en-20261231.md`，例图 `examples/misty-lilac-blue-knit.jpg`
- 墨绿钢桥金光黑围巾五图（埋围巾正脸/肩上回头/靠柱闭眼/近景侧脸/转头按围巾）`prompts/steel-bridge-golden-scarf-five-prompt-en-20261231.md`，示例 `examples/steel-bridge-golden-scarf.jpg`
- 沙丘墨蓝披巾金光六图（抱膝侧脸/正脸头发横飞/转头按披巾/肩上回头/披巾透光扬起/影子爬鼻尖特写）：`prompts/dune-blue-scarf-golden-six-prompt-en-20261231.md`，示例 `examples/dune-blue-scarf-golden.jpg`
- 樱花湖花影四图（闭眼侧脸靠树/趴石指尖碰水/水面倒影/躺草本子扣脸）：`prompts/cherry-lake-flower-shadow-four-prompt-en-20270101.md`，示例 `examples/cherry-lake-flower-shadow.jpg`
- 海鸥码头逆光四图（近侧脸头发盖脸/转头看海鸥/正脸影子头发前扑/下巴衣领扣子特写）：`prompts/seagull-pier-backlight-four-prompt-en-20270101.md`，示例 `examples/seagull-pier-backlight.jpg`
- 深秋红叶奶白高领五图（红叶眼睛特写/木屋窗口迎光/躺落叶俯拍/蹲落叶逆光/手挡光手影）：`prompts/autumn-red-leaf-cream-turtleneck-five-prompt-en-20270101.md`，示例 `examples/autumn-red-leaf-cream-turtleneck.jpg`
- 夜街慢快门闪光光线三图（回头光线甩/靠电线杆车灯带/转圈弧形光）：`prompts/night-flash-light-trails-three-prompt-en-20270101.md`，示例 `examples/night-flash-light-trails.jpg`
- 车窗夕阳小雏菊五图（车内窄光/后视镜眼睛/闭眼吹风侧脸/躺后座窗形光/车窗托下巴）：`prompts/car-window-sunset-daisy-five-prompt-en-20270101.md`，示例 `examples/car-window-sunset-daisy.jpg`
- 蓝调城市闪光四图（正面头发横脸/护栏回头/仰拍全天空/慢快门车灯拖影）：`prompts/blue-hour-city-flash-four-prompt-en-20270102.md`，示例 `examples/blue-hour-city-flash.jpg`
- 玉兰正午旗袍四图（花枝回头/侧脸举玉兰/微距单眼/玉兰叶影）：`prompts/magnolia-noon-qipao-four-prompt-en-20270102.md`，示例 `examples/magnolia-noon-qipao.jpg`
- 冬日车内围巾雪地四图（靠车门睡着/拉围巾看雪/围巾到鼻尖/窗边回头）：`prompts/winter-car-scarf-snow-four-prompt-en-20270102.md`，示例 `examples/winter-car-scarf-snow.jpg`
- 伦勃朗木屋护耳帽四图（聚光灯毛袖口/站姿插兜/反坐木椅/地毯仰脸挡光）：`prompts/rembrandt-cabin-earflap-four-prompt-en-20270102.md`，示例 `examples/rembrandt-cabin-earflap.jpg`
- 蓝天奶白针织四图（草坡躺侧脸/转圈裙摆/歪头摸发/弯腰看镜头）：`prompts/blue-sky-cream-knit-four-prompt-en-20270102.md`，示例 `examples/blue-sky-cream-knit.jpg`
- Y2K大背头杂志封面三图（全身墨镜/近景扶发/侧身回头）：`prompts/y2k-slickback-cover-three-prompt-en-20270102.md`，示例 `examples/y2k-slickback-cover.jpg`
- 冬日海边日落横版四图（正脸鼻影/回头半影/捧咖啡/闭眼侧脸）：`prompts/winter-seaside-sunset-four-prompt-en-20270102.md`，示例 `examples/winter-seaside-sunset.jpg`
