- [用户角色](user_role.md) — 射频博士生(南科大×鹏城联培直博),博士研究方向仍在探索、尚未聚焦(勿替用户预设方向),熟悉 CST/HFSS 脚本化仿真
- [order01 项目（文献复现）](project_order01.md) — 聚焦 CST 文献复现,根目录 C:\Users\DELL\Desktop\order01\,严禁 BO/代理/优化(红线只约束 order01 项目本身)；做该项目时第一件事读 order01\STATUS.md
- [cst_standard 项目（建模能力库）](project_cst_standard.md) — CST 标准建模库,根目录 C:\Users\DELL\Desktop\cst_standard\,含 22 个 standard skill(8 verified)+ 341 个 example VBA;与 order01 互补不混用
- [HFSS 自动化枢纽 + 用户级入口](project_hfss_auto.md) — C:\HFSS_auto(5 skill+模板,对标 C:\CST_auto) + 用户级 skill antenna-cae-automation(每 session 可见,路由 HFSS/CST 自动化);这台机器 HFSS 走 -RunScript 原生 oDesktop 不走 gRPC
- [ECBA_3m3 ADS去耦+一体化加工](project_ecba_3m3_decouple.md) — ★★★★可加工交付达成(2026-07-14):EM侧天花板(v6 公差级6/9)→馈电域DMN(v7,用户环境9/9)→全驱动判死(v8,波长锁死桥接)→**v9 Stage-B 几何化:DMN全部变成同轴孔内机械特征(销/缝/缩颈/凸缘),9/9全过,零PCB零元器件,±30µm公差100%通过**;交付件 FINAL_stageB\stageB_actS.aedt + 加工尺寸表(VERDICT.md);★可复用方法论=**反解标定**(导9×9复数S拟合出几何实际产生的L/C,一次求解换标定曲线,取代盲扫);速查 v9_stageB\INDEX.md;旧底座 v4_integrated 7/7 不动
- [ECBA_3m3 box-7/7 NSGA-II 搜索](project_ecba_3m3_nsga.md) — 盒内纯参数天花板5/7(g10从不到3.2);⚠️已被ADS去耦路线突破,见project_ecba_3m3_decouple;目录已归档至archive\03_box_constraint_search\
- [09_lyu_sfn_2022 paper（当前推进）](project_lyu_sfn_2022.md) — order01 第 9 篇,IEEE TAP 串馈天线阵列,Phase 1 v1-v5 全 FAIL（谐振位置 5.2GHz 而非 4.5GHz）;[26] 非必需,Fig 8(a) 本身是 ground truth
- [《天线理论与技术》Paper 4 课程项目](project_tianxian_paper4.md) — 全波 ME dipole 复现,Week 1 done (v5 -39.77dB @ 31.48GHz, 但 contig BW 仅 2.8% vs paper 75.6%); 与 order01 分离,根目录 C:\Users\DELL\Desktop\《天线理论与技术》\final project\
- [CST AI 平台项目](project_cst_ai_platform.md) — 已退役（2026-05-03），仅作只读借鉴源，禁止写入
- [ECBA 可加工化全史(3×3+8×8两条线)](reference_ecba_carrier_detune.md) — 3×3载板失谐→broken-patch解;8×8无约束线V15(5/5,ads_8m8_V15_em080a51.aedt);★8×8一体化加工约束线actA(2026-07-10,严判5/5,edge_move=0靠inner_L+ds_ads+cav_Lx另辟蹊径,颠覆"edge_move0.80是activeS必需"旧结论);三目录2026-07-10已重整见内
- [新自由度 > 盲扫](feedback_new_dof_over_blind_sweep.md) — ★多指标只在彼此间对冲=缺一个自由度(不是缺参数值);停扫、回文献找已知技法(broken-patch ADS 实证);治标≠治本;build≠验证
- [自主推进偏好](feedback_autonomy.md) — 不要频繁停下确认,自己查资料/试验/验证后再下结论（红线除外）
- [中文表述](feedback_chinese_language.md) — 所有回复统一用中文;术语/引文/代码/文件名保留英文原样
- [校园IP抓非开放文献](reference_institutional_lit_fetch.md) — ★本机真Chrome过Incapsula抓IEEE付费PDF;已封装用户级skill institutional-lit-fetch;curl/WebFetch都不行只有本机浏览器行;跑脚本用 py -3.13
- [前置项前置](feedback_frontload_blockers.md) — 需用户确认的拦路石(驱动版本/设计名/变量/文件)要在长操作命令之前查掉,别塞命令末尾
- [HFSS 整套参数转移用 CSV 导入工具](feedback_hfss_csv_param_import.md) — 设计间转移 Design Properties 组合直接调原生 CSV Import(或 driver OPT_CSV),别文本硬改 .aedt(踩 read-only/丢文件/不同步派生公式)
- [不要被继承的 OQ 阻塞](feedback_dont_block_on_inherited_oq.md) — 接力前任 .progress.md 时质疑"必需外部资源"声明,先看原始 PDF 图本身是不是 ground truth
- [Hybrid SOP 工作模式](feedback_hybrid_sop.md) — 复现 paper 时 order01(工作流)× cst_standard(知识库)联动,职责分明双向反哺
- [CST 2025 syntax 踩过的坑](reference_cst_2025_syntax_traps.md) — DiscretePort 用 Point1/Point2 不是 SetP1/SetP2; Material 用 .Create 不是 .CreateConditional; 等 5 类坑
- [HFSS IronPython 脚本踩坑](reference_hfss_scripting_traps.md) — DuplicateAlongLine 崩溃阈值/累积限制/FADDM清理顺序/SetSolutionType/对象命名规律；两段式构建范式
- [HFSS FADDM SaveFields 爆盘陷阱](reference_hfss_faddm_savefields_trap.md) — FADDM单胞扫描求解必须 SaveFields=False(体场每个240MB爆盘+污染解状态)；要增益用 SaveRadFields；逐个set_var+Analyze别走parametric
- [★HFSS 连接仪式](reference_hfss_connect_ritual.md) — 碰HFSS前先跑 C:\HFSS_auto\hfss_connect.ps1 见"HFSS OK"再动(根治每session重解握手);默认Guard不杀活进程,清场加-Force;只走-RunScriptAndExit永不试gRPC/COM
- [ANSYS 许可证 vendor daemon 复活](reference_ansys_license_lmreread.md) — HFSS只读打不开/报vendor daemon down(-97/-95)用 lmutil lmreread 复活,别重启共享服务(被拒)；hub无license skill
- [飞书桥接](project_feishu_bridge.md) — claude-to-im 把飞书接到 Claude Code,已验证;含 Windows 补丁,重装 skill 会冲掉需重做
- [lark-cli im 发送陷阱 + 机器人身份](reference_lark_im_send_trap.md) — im send 的 --markdown 不展开 @文件/stdin(会发字面量),必须 "$(cat file)" 内联+mget回读验证;本机 lark 机器人是 codex虾 非 cc虾,无法冒充 cc虾 发送
- [保持 cwd hub 不切换](feedback_keep_cwd_hub.md) — CC memory/session 按 cwd 分区,继续从 C:\Users\DELL 启动跑所有项目;C:\HFSS_auto 已 git 化,3 个递归脏 key 已归档
- [方案结论前先存模型](feedback_save_model_before_conclusion.md) — 多方案对比/让用户选之前,把每个方案代表模型存到工作目录方便直接打开验证;电路域预测不如能亲手解的.aedt可信
- [3×3 本机求解即权威 + 存档](feedback_3m3_local_solve_authority.md) — ★3×3算量小,我直接用本机2025R2求解验证下结论不必等用户(8×8仍走服务器);重要aedt+csv必须存档到显眼处
- [HFSS一次求解看增益+activeS](reference_hfss_activeS_gain_combined.md) — activeS写成S参数输出变量(不依赖Edit Sources)+源设port5单激励→一次求解元件增益/activeS/S全对免切;脚本combined_report_gen.py已验证

## 项目 context 分层（2026-05-18 改造，见 [context 分层](feedback_order01_context.md)）
启动只读 L1+L1.5+一个 RESUME.md，其余 lazy load：
- L1 自动加载：`CLAUDE.md` / `AGENTS.md` — 项目宪法（红线/路径/约定）
- L1.5 每 session 必读：`STATUS.md` — 状态仪表盘（已瘦身，只放当前任务+下一步）
- L2 任务定向读：`papers/XX/RESUME.md` — 单篇续作简报（覆盖式，继续该篇时唯一必读）
- L3 懒加载：`PLAYBOOK.md`（流程细则）/`PROJECT_MAP.md`（队列/完成案例）/`skills/INDEX.md`/`.session-protocol.md`/`papers/XX/.progress.md`

- [ECBA 8×8 阵列（已归档两版）](project_ecba_8x8_faddm.md) — 2026-06-17 按 ToZhao 格式归档:自建 C:\HFSS_auto\ECBA_8x8\ECBA_8x8_brickwall\ + 老师版 8m8_toZhao\(各 docs/logs/results/scripts);64元素砖墙建完,但 WavePort 批量装配死结(实际是Hybrid非DrivenModal+残缺端口污染.aedt),解法须文本清洗.aedt+真切DrivenModal
- [ECBA 8×8 done01 交付件](project_ecba_8x8_done01.md) — ★4/4攻坚终判不可达(iso↔match基本对立,22点3×3前沿+8×8真值双锁);交付基线3/4为最优工作点;设计名8m8_delth_wall,3×3代理12×提速,证据链见 ECBA_done01\4of4_VERDICT.md
- [ECBA 两份报告共同结论 + 新一轮 mandate](reference_ecba_two_theorems.md) — 两条"定理"+1.9dB迁移律+负结论;⚠️**定理Ⅱ 2026-07-01已部分证伪**(Γ^act是ARC定义非发现;隔离↔匹配对立有DMN反例Xia2015,仅no-compensation下成立=conditional bound);实测数值可信/AI因果解释须验证;去耦网络杠杆=已知Andersen-Rasmussen1976非原创

## 已归档（指针，非自动加载）
- `C:\Users\DELL\Desktop\order01\archive\MEMORY\2013_chen.md` — 基线复盘要点
