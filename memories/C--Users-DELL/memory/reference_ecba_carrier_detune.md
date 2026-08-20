---
name: reference_ecba_carrier_detune
description: ECBA可加工化全史:3×3载板失谐→broken-patch解;8×8无约束线V15(5/5,edge_move0.80)与★一体化加工约束线actA(5/5,edge_move=0靠inner_L/ds_ads/cav_Lx另辟蹊径);几何避坑
metadata: 
  node_type: memory
  type: reference
  originSessionId: e6c74b69-469d-4671-9e38-cfa43cbc7003
---

ECBA 腔背 E-slot 阵列"可加工化"(悬空 PEC 贴片 → 贴片蚀刻在介质载板上 + 泡沫支撑,用户 2026-07-02 选"泡沫填充+载板")的关键发现:

**载板会失谐元件**:口径(z≈10.1)上方 ~7mm 处一片连续介质载板对口径近场加载 → 元件**带宽失谐**。RO4003C **0.508mm εr3.55** 把 avg 回损从悬空的 −22 抬到 −13dB(差 5.5dB),且**任何重匹配旋钮都救不回**(z_ads/inner_L/f_delh 全试:抬 z_ads 反砸隔离/S95,缩 inner_L 让 S55 更差)。失谐对 z_ads **不敏感** → 是近场加载不是反射相位。

**解法 = 最薄层压板(Path B)**:悬空版本就是 7/7(只是不可加工);厚度/εr→0 精确退回悬空。实测 0.254mm εr2.2 → avg 恢复 −19.25(5/7,仅 S95/S55 各差 ~0.2);5mil(0.127mm)更接近 7/7。**载板对 3×3 是纯机械支撑,不是 EM 元件**。驱动 `OPT_SUP_ER` 调 εr、OV 里 `sup_h` 调厚度(★sup_h/z_foam0 须排除在通用 OV set_var 循环外,由 manuf 块 new_var 创建,否则报 "Property sup_h does not exist")。

**★真正的解 = broken patch(Wu 2017;2026-07-04 达成盒内可加工 7/7)**:Path B 薄载板只到 6/7(S95 卡 −21.28,差 0.22),根因是**实心大贴片谐振破坏匹配**,逼 a_ads/inner_L/id/fd 三方对冲永远差 ~0.2。改成**每口径 2×2 碎片阵**(4 片、单片 <λ/3 非谐振,`OPT_SHAPE=broken`/`OPT_NBREAK=2`,make_ads 返回列表 main 用 extend)→ **不动匹配**(S55 松到 −12.6/avg −22),腾出预算后**抬 z_ads 把 S95 顶过 −21.5**(实心抬 z 会砸匹配,碎片不会)。成品 **`ads_manuf_broken7of7_3m3.aedt`**:a_ads=6.6 / z_ads=19.3 / ds_ads=0.5 / 5mil εr2.2(RT/duroid 5880)/ 晶格 21.9×20.9 / idelh−1.15 fdelh−0.5 iL6.47;MaxPass8 坐实 7/7(S95 −21.53 薄余量 0.03、avg −18.83,z19.0–19.5 整段成立=±0.25mm 泡沫容差),ToZhao 设置未求解。设计法(Wu):**片尺寸定反射幅度、片高度定反射相位、碎片化避谐振保匹配**。

★2026-07-07 目录重整(v2,无 models/ 包装层):**已过期**,`v3_manuf_broken_patch_FINAL` 早被 v4 取代且已挪进 archive,见文末 2026-07-10 段。原文 `references\wu2017_ads.pdf/.txt`(路径不变)。

**几何避坑**:定位口径必须用 `GetObjectBoundingBox`(顶点法对圆柱腔/探针少算高度 10.1→实际探针 10.18/带参 10.73,泡沫底切穿元件报 intersect);泡沫底 = dev_top(扫所有非 vacuum/非 PML 实体真高)+0.3mm 气隙;泡沫+载板从空气域 Subtract KeepOriginals 挖出避重叠(3×3 空气域='ABC' z[0,26];8×8='ABC1' z[−10,26],PML 在 z≥26)。build 阶段不校验,须 Analyze 才暴露 intersect。

**★8×8 5/5 攻坚(2026-07-04,ADS_8x8 现役战场)**:老师把 3×3 7/7 扩成 8×8(`ADS_8x8\ads_7of7_8m8.aedt`,design 8m8=64实心ADS/8m9=无ADS对照/3m3),服务器 4/5 唯 activeS −7.9(φ=−45° 两对角@7.9–8.0)。**3×3 复数S代理管线**(`ECBA_3m3_decouple\scripts\run_ads_active.py`:Srow5c re/im 报表→扫描相位合成 activeS(5);⚠️ExportNetworkData 在 IronPython 下彻底废必须走报表通道且须解算同session导出;δ_act=+1.56/δ_iso=+1.4 校准,复现φ=−45签名)。5波24解结论:**病根=元件级带边有源失配(连无ADS都挂−8.97预测),notch_p 是φ=−45专属旋钮**(−1.327→0 拉平四对角+1.2dB),z18微叠加,f_delh=0/sy收窄/halfgrid×np全反向或不叠加,ADS拆不得(iso/g12承重)。V1/V2 真值:act +1.2↑至−8.56/−8.46 仍差;δ≈1.6 常数被坐实("np拉平会缩δ"证伪)。**Round2(waves6-12)破局链**:分角 δ 分解→唯一绑定项 (−45,+45)(δ_op=2.54,φ+45 的 δ 为负=8×8 反而更好);**cav_Lx 15.548→15.9 新盆地**(φ−45 +0.5 且 iso 修到 −21.8 严判也过);**新盆地重定心**:a_ads 最优 5.7→5.2(op 预测 −9.81→−10.64)、nL4.5/np0/z18。**★终局(2026-07-05 真解):工作带(8–12)5/5 达成,V3/V4 双双全过**;推荐 **V4=`ads_8m8_V4_a54Lx159.aedt`**(act −10.32 零失效/iso −20.82/E20.17;严判仅剩 7.9 点 act −9.52 单条,iso 严判也过)。制胜配方:cav_Lx15.9+np0+nL4.5+z18+a5.4。预测模型验证:op ±0.2、严判 ±0.03=代理已是仪器。7.9 点若必须过→馈电网络/阵列级手段,新战役。

**★2026-07-06 判据订正(用户澄清,颠覆性):三面增益指标 = 45°束指处的实际值(Theta==the_),不是曲线峰值(峰值搜索会误读栅瓣/旁瓣虚高)。** 订正后重评 V1–V10:H 从不是瓶颈;**E@45° 随 cav_Lx 单调恶化**(V1/V2 原版 Lx15.55 过 20.06/20.17;V3 起 Lx≥15.9 全部跌破 20,此前误判"封顶 19.95"其实是错口径)。当前最优 V8/V10 仅 4/5(E 差 0.26)。**挖矿突破**:3×3 代理点 g10(Theta45/Phi45/f10GHz)恰好精确对应订正后 E 的绑定点,用真值锚校准 **δ_E=g10+17.0(±0.02,极稳)**、δ_D=g12+17.95;回扫 175 历史点找到 **Lx15.9(非16.1+)+ a5.0 + notch_L 复位4.33 + notch_p 再推负(−0.2~−0.3,此前从未在此格测过)+ f_delh−0.7** 是首个三项(act/E/iso)预测同时逼近的格子。交付 V13(a5.0/np−0.3,E_pred20.05最强/act稳过/iso边缘)/V14(a5.1/np−0.2/fd−0.8,iso/act最稳/E差0.04)。方法论:**旧判据一个订正,12波"逼近收官"的判断集体作废**——这提醒任何"代理→真值"的记分口径本身也要害怕用户澄清式的推翻,不能只信自己写的记分脚本。**V13/V14真解(4/5):iso@7.9(δ+1.77)+E@10双卡~0.03–0.11,Lx15.9六旋钮(a/np/fd/nL/Lx/z)只在三者间搬,cav_Lx=iso↔E跷跷板。★Round8突破:`edge_move`(辐射边偏移,24波从未扫)正交抬iso@7.9(em0.58→0.80 iso代理−21.68→−21.91)不伤E/act,+a_ads同帮iso&g10→首个五项代理全带>0.1真余量。交付 V15(em0.80/a5.1,最均衡)/V16(em0.90/a5.1,iso最强)。教训重申:多目标死锁时,答案往往是一个从没进过搜索集的正交旋钮(edge_move),不是已试旋钮的再组合——见[[feedback_new_dof_over_blind_sweep]]。**

**★★★战役收官(2026-07-07):V15真解严判(7.9-12.1GHz)5/5全过**(activeS-10.644/iso-20.130/S2828-13.292/H22.04/D20.86/E19.997≈20.00压线在MaxPass精度内);V16(em0.90)4/5仅E差0.03。**最终交付 `ECBA_8x8\ADS_8x8\ads_8m8_V15_em080a51.aedt`**(8m8 design)。制胜配方=cav_Lx15.9+notch_p-0.3+z18+a5.1+f_delh-0.7+★edge_move0.80(24波最后才扫到的正交第7维,突破iso↔E死锁)。16真实服务器候选(V1-V16)+~40波3x3代理搜索完整历程见 `ADS_8x8\ACTIVES_5of5_CAMPAIGN.md`。可加工版ADS 3×3(broken-patch,box-internal 7/7)独立交付于 `ECBA_3m3_decouple\v3_manuf_broken_patch_FINAL\ads_manuf_broken7of7_3m3.aedt`(与8×8战役是两条并行线,3×3早于8×8完成,3×3的broken-patch/薄载板配方未移植到8×8——8×8走的是老师原始实心ADS+cav_Lx/edge_move新盆地路线,两者是独立的两次胜利)。方法论:①代理→真值必须分角分带校准(整体 worst 的 δ 会骗人);②换盆地(cav_Lx)后所有旧最优须重定心(a 轴迁移 = 决定性收益);③结构变体(双层/偏移/halfgrid)在本拓扑全负效。详见 `ADS_8x8\ACTIVES_5of5_CAMPAIGN.md`。

**旧一轮头对头终判(2026-07-03,已被上一段部分推翻语境——当时结论针对 delth_wall 老tune):ADS 对 8×8 有害,不该加。** 三版头对头(同晶格 sx22/sy20,MultiFreq8/10/12 MaxPass8+401点):干净 **`8m8_JLC` = 4/4**(activeS−10.26/隔离−20.25/S2828−11.11/增益全过,均薄余量,7.9G带边隔离−19.77会差0.23);delth_wall+载板-only(WAIM)=3/4(activeS−7.71);delth_wall+载板+a5.7实心ADS=2/4(activeS−5.50 且 S2828−8.98 匹配也崩)。**activeS 单调恶化 −10.26→−7.71→−5.50**,ADS 唯一改善的隔离本就达标=无用。根因=实心贴片谐振破坏匹配(Wu2017 要求碎片贴片才不动匹配);且隔离本就不是问题,ADS 无用武之地。**归档 `C:\HFSS_auto\ECBA_8x8\ADS_8x8\`**(SUMMARY+3模型+3×5CSV+score_wide.py)。⚠️注意:早前"8×8 activeS 失败/4/4不可达"是继承自 AI 报告+done01终判(针对 delth_wall),我没先解干净基线就堆 ADS = 方向性失误;干净 JLC 一直能 4/4。记分:宽表用 `ADS_8x8\scripts\score_wide.py`,长表用 `analyze_8m8_csv.py`。见 [[project_ecba_8x8_done01]] [[reference_ecba_two_theorems]] [[feedback_dont_block_on_inherited_oq]]。

## ★★★8×8 一体化加工约束线(2026-07-08~10,与上方 V15 无约束线并存,两者不互相取代)

**背景**:[[project_ecba_3m3_decouple]] 里 3×3 已用一体化加工约束(edge_move=0/inner_delh=0/f_delh≤−1.75,泡沫平贴腔顶)拿到服务器7/7(`ads_integ_w5_np14_3m3.aedt`)。把这套配方原样迁移到8×8(64元素,design `8m8_delth_wall`)——**这是与 V15(design `8m8`,无此约束)完全独立的第二条产品线**,答的问题不同(V15=不要求一体化加工时的最优;本节=要求一体化加工时的最优)。

**★关键发现,颠覆此前"edge_move≈0.80 是 activeS 必需品"的结论(见上方2026-07-06段)**:忠实迁移基线(w5,edge_move=0)服务器真值 **4/5**(activeS −8.73,差1.27,6配置失守),与V15战役"activeS需要edge_move≈0.80"的预判一致,像是要重蹈覆辙。但3波32点搜索后发现:**edge_move并非唯一杠杆**——`inner_L 6.2→6.5` + `ds_ads(碎片间隙) 0.5→1.0` + `cav_Lx 15.548→15.7`,在edge_move**依然锁死为0**的前提下,把activeS从4/5救到**严判5/5全过**(actA:activeS全局最差−10.025dB,0个失守配置,iso裕0.23,S2828裕2.25,H/D/E增益裕0.31–1.44)。inner_L↑是新盆地里φ+45对角的主杠杆(此前notch_p拉平杠杆在此盆地方向反转,已证伪),ds_ads↑是θ=0族+φ−45族的胶水,cav_Lx买回最后的iso/边界余量。**结论:activeS对edge_move的依赖不是绝对的,存在另一条不动edge_move、靠元件级匹配(inner_L)+ADS碎片间隙+晶格微调达标的路径**——这是对 [[reference_ecba_two_theorems]] 定理Ⅱ(隔离↔有源匹配对立)的又一个实证反例式补充:约束把一个"逃逸路径"堵死后,系统在**别的正交自由度**里又找到了新的逃逸路径,而不是必然被锁死。

对照候选 actB(仅inner_L+ds_ads,无cav_Lx)服务器判4/5(12.1GHz频带边界失守一项,差0.11,iso裕仅0.08)——cav_Lx15.7是actA优于actB的临门一脚。

**交付件**:`ADS_8x8\v4_w5_8x8\ads_8m8_v4_actA.aedt`(design `8m8_delth_wall`)★采用。完整攻坚记录+判定表见 `ADS_8x8\v4_w5_8x8\DELIVERY_8x8_v4.md`。

## ★2026-07-10 三目录(ECBA_3m3/ECBA_8x8/ADS_8x8)全面重整

按版本/批次归档历史文件,根目录只留当前/常用:
- `ECBA_3m3\` 根:留 done01/ToZhao/decouple/sources;历史归 `archive\`(四批次)。
- `ECBA_8x8\` 根:留 `ECBA_done01\`(基座)+ `ADS_8x8\`(主战场)+ `tools\`(通用脚本);历史归 `archive\`。
- `ADS_8x8\` 内:留 `ads_7of7_8m8.aedt`(基线)+ `ads_8m8_V15_em080a51.aedt`(无约束线当前最优)+ `v4_w5_8x8\`(一体化加工线主战场,内部已精简至只留actA)+ `scripts/logs`+3份战役叙事文档+新建`INDEX.md`(说明两条并存最优);V1-V14/V16/NA1-4/NB1-4/w5基线/actB全部归 `archive\`。
- 全部 `.aedtresults` 求解缓存已清空(可重新求解生成,gitignored)。**未修改任何 .py 脚本内容**,只移动文件+改文档;被归档文件夹自身脚本的HERE/ROOT路径未同步更新,重跑前先查。git checkpoint:整理前 commit `e67a93d`,整理后 `64099263`。

新的权威索引:`ECBA_3m3\README.md`、`ECBA_3m3\ECBA_3m3_decouple\INDEX.md`、`ECBA_8x8\README.md`(新建)、`ADS_8x8\INDEX.md`(新建)、`C:\HFSS_auto\CLAUDE.md` 目录地图段。旧 memory 里任何指向 `v3_manuf_broken_patch_FINAL`(未加archive前缀)、`ADS_8x8\ads_8m8_V1~V16`(除V15外,未加archive前缀)的路径均已过期,续作先按上述新索引核实当前路径再动。
