---
name: ai-portrait-photo
description: 生成同一个人69套AI写真提示词，含锁脸方法、借维度规矩和翻车检查清单。用户要写真提示词、复刻写真光感、换姿势，或想让AI角色保持同一张脸时使用。
---

# AI写真 Skill

只要写真：一个人、一套光、一个机位拍一组。重要的是拍摄、光感、皮肤和头发质感。prompts/里69套，每套一条现成提示词，姿势逐张锁定，示例图在examples/。

## 用法

1. 从prompts/选一套，索引见README。
2. 锁脸：用2-3张清晰脸图作身份参考，只参考脸。文字锁不住脸，不要混其他脸型，不要拿生成图再当身份参考。
3. 借维度：借角度、姿势、光、质感时只借点名的那个，其他不变，不复制参考图的脸。
4. 局部改：只改指定图片的指定元素，不要整图重生。
5. 交付前放大检查：手和手指、发型、耳环有无、光的方向和落点、皮肤细腻度、镜子倒影一致。像不像由用户判断。
6. 默认：嘴唇自然闭合不嘟不露牙，指甲正常，墨镜大耳环默认不要，除非套装指定。

## 提示词规则

- 英文，脚本计数报实际字符，内容不重复，结尾完整。
- 光写三件事：从哪来、打在哪、影子什么样。
- 动作拆到骨架：手、头、眼神、身体朝向分别写。
- 负面约束写成正面锁定。

## 边界

只用于用户自己的虚拟角色。不根据真实人物照片生成写真，不用真实人物名字模仿长相。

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
