# Automotive book knowledge (canonical-derived)

Source: `book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8`

Review: `GENERATED_REVIEW_PENDING`

This is an original summary, not a reproduction of source text; scope and evidence follow each claim.

- **feeds_power_through**: 蓄电池正极经 FL MAIN 3.0W 主熔丝向起动机及全车配电母线供电（printed 3 配电图与 printed 4 启动/充电图一致）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p6:e4, book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p7:e4.  
- **feeds_power_through**: 蓄电池经 120A ALT 熔丝向点火开关 AM1/AM2 支路供电。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p7:e1, book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p6:e1.  
- **has_specification**: FL MAIN 主熔丝额定规格标注为 3.0W。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p6:e4.  
  Applicability: `{"engine":["2AZ-FE","2GR-FE"],"make":"Toyota","market":null,"model":"凯美瑞/Camry","model_code":null}`  
- **has_specification**: 交流发电机主熔丝额定电流 120A。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p6:e1.  
  Applicability: `{"engine":["2AZ-FE","2GR-FE"],"make":"Toyota","market":null,"model":"凯美瑞/Camry","model_code":null}`  
- **has_specification**: ST/AM2 熔丝额定电流 30A，向点火开关 AM2(针5) 供电。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p7:e1.  
  Applicability: `{"engine":["2AZ-FE","2GR-FE"],"make":"Toyota","market":null,"model":"凯美瑞/Camry","model_code":null}`  
- **has_specification**: AM1 熔丝额定电流 7.5A，经 O 色线向点火开关 AM1(针4) 供电。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p7:e1.  
  Applicability: `{"engine":["2AZ-FE","2GR-FE"],"make":"Toyota","market":null,"model":"凯美瑞/Camry","model_code":null}`  
- **has_specification**: GAUGE NO.1 熔丝(IG 电源)额定电流 10A，经 R/O 线向发电机 IC 调节器 IG 端供电。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p7:e6.  
  Applicability: `{"engine":["2AZ-FE","2GR-FE"],"make":"Toyota","market":null,"model":"凯美瑞/Camry","model_code":null}`  
- **has_specification**: GAUGE NO.2 熔丝(IG 电源)额定电流 7.5A，经 GR 线向充电指示灯 IG2 侧供电。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p7:e6.  
  Applicability: `{"engine":["2AZ-FE","2GR-FE"],"make":"Toyota","market":null,"model":"凯美瑞/Camry","model_code":null}`  
- **has_terminal**: E23 点火开关端子：AM1(针4,进线O)、ACC、IG1、ST1(针3,出线GR)、AM2(针5,进线B)、IG2、ST2(针7,出线L)。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p7:e1.  
  Applicability: `{"engine":["2AZ-FE","2GR-FE"],"make":"Toyota","market":null,"model":"凯美瑞/Camry","model_code":null}`  
- **connects_to**: 点火开关 ST2(针7) 经 L 色线、AE7 针2 接启动继电器线圈；ST1(针3) 经 GR 线、[3F][3E] 接 EA1 针6。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p7:e1, book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p7:e3.  
- **enables_starting_for**: M/T 车型：A22 离(高)合器启动开关串入启动继电器线圈回路（G 色线）；A22 名称首字在 150/300dpi 下离/高字形相近，按丰田 M/T 标准配置判读为离合器启动开关，保留 PARTIAL。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p7:e2.  
  Applicability: `{"engine":["2AZ-FE","2GR-FE"],"make":"Toyota","market":null,"model":"凯美瑞/Camry","transmission":["M/T"]}`  
- **enables_starting_for**: A/T 车型：P/N 位置开关矩阵(L/B/P/N)经 C1(A)/B(B) 中继线连接器(9A:2GR-FE/5B:2AZ-FE)参与启动使能回路；CA2 针8→Y(A/T)→变速器 ECU<7-23>。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p7:e7.  
  Applicability: `{"engine":["2AZ-FE","2GR-FE"],"make":"Toyota","market":null,"model":"凯美瑞/Camry","transmission":["A/T"]}`  
- **has_terminal**: 启动继电器端子：线圈 5/1，触点 3/2；触点侧 GR 与 SB 两线的输入/输出方向在分块边缘未能完全区分（PARTIAL_UNCONFIRMED，不作诊断结论）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p7:e2.  
  Applicability: `{"engine":["2AZ-FE","2GR-FE"],"make":"Toyota","market":null,"model":"凯美瑞/Camry","model_code":null}`  
- **receives_power_from**: 起动机(C3(A)/C29(B)/D1(C)) B 端经 B 色线、C 接点、FL MAIN 3.0W 熔丝接蓄电池正极；磁性开关由 CA1(针1) B 线（A/T:A / M/T:B）供电；电机壳体接地。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p7:e4.  
  Applicability: `{"engine":["2AZ-FE","2GR-FE"],"make":"Toyota","market":null,"model":"凯美瑞/Camry","model_code":null}`  
- **has_subcomponent**: 起动机包含磁性开关（电磁开关）与 M 电机两部分（图示）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p7:e4.  
  Applicability: `{"engine":["2AZ-FE","2GR-FE"],"make":"Toyota","market":null,"model":"凯美瑞/Camry","model_code":null}`  
- **has_subcomponent**: 发电机内置三相定子绕组与 6 管整流桥（图示），整流输出经 B 端（针1:A=2GR-FE / 1:B=2AZ-FE）以 B 色线并入 FL MAIN/蓄电池母线。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p7:e5.  
  Applicability: `{"engine":["2AZ-FE","2GR-FE"],"make":"Toyota","market":null,"model":"凯美瑞/Camry","model_code":null}`  
- **has_subcomponent**: 发电机内置 IC 调节器，端子 B/M/S/IG/L（针 B; M=3B; S=1B; IG=2B; L=4B）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p7:e5.  
  Applicability: `{"engine":["2AZ-FE","2GR-FE"],"make":"Toyota","market":null,"model":"凯美瑞/Camry","model_code":null}`  
- **connects_to**: IC 调节器 M 端(针3) 经 L 色线(2AZ-FE)、[3B] 接线位置接发动机 ECU<8-9>。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p7:e6.  
- **connects_to**: IC 调节器 IG 端(针2) 经 R 线、[2B]→10 CA2→14 EA1→16 IH 接 10A GAUGE NO.1(IG) 熔丝。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p7:e6.  
- **connects_to**: 充电指示灯一端 IG2(针13) 经 GR 线、[3Q][3G]、[12 IG] 接 7.5A GAUGE NO.2(IG)；另一端 CHG-(针23) 经 Y 线、[4B] 接发电机 L 端(针4)。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p7:e6.  
- **connects_to**: 发电机 IC 调节器 L 端经 Y 色线接组合仪表 F1(A)（充电指示灯 CHG- 侧）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p7:e6.  
- **receives_signal_from**: 发动机控制系统经 CA2(针7)→W(A/T)→V(蓝箭头=传感器/反馈) 与调节器/发电机相关信号相连（图例颜色定义反馈方向）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p7:e7, book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p6:e6.  
- **connects_to**: 点火电路：四个点火线圈 C11/C13/C12/C14（黑色4针）1=+B(BR 母线)、4=GND(W-B 经 C4 接地)；IGT1/2/3/4（W/G-R/G/LG，绿色执行器信号）与 IGF（W-L，蓝色反馈信号，图例定义）汇合接发动机控制模块<8-10>。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p6:e3, book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p6:e6.  
  Applicability: `{"engine":["2AZ-FE","2GR-FE"],"make":"Toyota","market":null,"model":"凯美瑞/Camry","model_code":null}`  
- **connects_to**: C16 静噪滤波器(点火右) 针1 接 IGF(W-L) 汇流线（图示）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p6:e3.  
  Applicability: `{"engine":["2AZ-FE","2GR-FE"],"make":"Toyota","market":null,"model":"凯美瑞/Camry","model_code":null}`  
- **feeds_power_through**: 配电：30A 主电喷装置(Y)→[12 1E]→电子控制喷油装置继电器→[6 1B]→B→15A 2号电喷(R)/10A 3号电喷(GR)；15A 喷油(点火)熔丝经 7→10 B 接线位置向点火线圈 +B(BR) 母线供电。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p6:e3, book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p6:e2.  
  Applicability: `{"engine":["2AZ-FE","2GR-FE"],"make":"Toyota","market":null,"model":"凯美瑞/Camry","model_code":null}`  
- **has_terminal**: 右后除霜继电器端子 4/5/3/1/2，关联 W-B/Y/W/G/V 色线与 50A 右后除霜、10A 后视镜加热熔丝。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p6:e2.  
  Applicability: `{"engine":["2AZ-FE","2GR-FE"],"make":"Toyota","market":null,"model":"凯美瑞/Camry","model_code":null}`  
- **identifies**: 图内接线位置代号（1A/1B/1C/1E/1F/1G/1I/3E/3F/3G/3Q/12/16/IH/FE3 等）按图集识读页的代号体系标注接线盒/中继位置。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p4:e1, book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p6:e1.  
  Applicability: `{"engine":["2AZ-FE","2GR-FE"],"make":"Toyota","market":null,"model":"凯美瑞/Camry","model_code":null}`  
- **identifies**: 中继线连接器代号 A41(A)/A42(B)、C1(A)/B(B) 用于跨区导线中继（printed 4）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p7:e7.  
  Applicability: `{"engine":["2AZ-FE","2GR-FE"],"make":"Toyota","market":null,"model":"凯美瑞/Camry","model_code":null}`  
- **uses_wire_color**: 配电/启动/充电回路接地采用 W-B 色线，接地点含 A1、A3、C4 及起动机/蓄电池壳体接地（图示）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p7:e4, book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p6:e3.  
  Applicability: `{"engine":["2AZ-FE","2GR-FE"],"make":"Toyota","market":null,"model":"凯美瑞/Camry","model_code":null}`  
- **connects_to**: 变速器 ECU<7-23> 经 Y(A/T)/L-B/L(2GR-FE) 与 P/N 位置矩阵相连（printed 4）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p7:e7.  
  Applicability: `{"engine":["2AZ-FE","2GR-FE"],"make":"Toyota","market":null,"model":"凯美瑞/Camry","transmission":["A/T"]}`  
- **documented_in_analysis**: 分析栏列出整车配电说明与编号(1)-(16)熔丝供电路径（可读部分：40A 冷凝器风扇/发电机励磁/50A 主风扇/40A 散热器风扇/50A 加热器/30A ABS 2号/50A(ABS 1号?)/25A 1号门/15A 右前雾灯/7.5A OBD/30A 电动座椅/25A 电动窗/30A 天窗/7.5A 空调/10A 制动灯），右缘裁切尾字不全，完整文本待原图复核。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p6:e5.  
  Applicability: `{"engine":["2AZ-FE","2GR-FE"],"make":"Toyota","market":null,"model":"凯美瑞/Camry","model_code":null}`  
- **expected_operation**: 推断（非本书断言）：启动继电器线圈经 ST2→L 得电、触点接通后由 GR/SB 支路向磁性开关供电——该方向性判断部分依赖常规继电器拓扑推断，图中触点进出方向未完全可辨。  
  Source kind: `MODEL_INFERENCE`; status: `EXTRACTED_UNCHECKED`; evidence: NONE.  
  Applicability: `{"engine":["2AZ-FE","2GR-FE"],"make":"Toyota","market":null,"model":"凯美瑞/Camry","model_code":null}`  
- **supplies_power_to**: BAT 侧 10A ETCS 保险丝的输出经接点转接后以 LG 线接入发动机ECU 的 +BM 引脚（3(A)）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e1, book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e2.  
- **supplies_power_to**: 10A EFI NO.1 保险丝输出经 2(1A) 接点、W 线进入中继线连接器 A41(A)/A42(B) 的 8(A)/9(A)，换色为 Y 线后接到发动机ECU 的 BATT 引脚（20(A)）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e2.  
- **supplies_power_to**: 15A EFI NO.2 保险丝输出以 R 线向发动机ECU +B（2(A)）馈电；图中该保险丝与 10A EFI NO.3 各引出一根 R 线，两者与 +B/+B2 的逐一对位按并列关系记录。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e1, book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e3.  
- **supplies_power_to**: 10A EFI NO.3 保险丝输出以 R 线向发动机ECU +B2（1(A)）馈电（与上一条同属两根并列 R 线）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e1, book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e3.  
- **supplies_power_to**: 30A EFI MAIN 保险丝（BAT 侧）的输出经接点（1）及 12(1E) 等转接点引至 EFI 继电器触点一侧。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e1.  
- **wired_to**: C/OPN 继电器触点输出经 GR 线、接点 13(1E) 与 NA1 转接后向下行至 N10 燃油泵。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e1.  
- **wired_to**: 燃油蒸发ECU 的 MGND 端（脚6，W-B 线）经 NA1 与 CA2/CA3 转接接到发动机ECU 的 MPMP 引脚（34(A)）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e1.  
- **wired_to**: 燃油蒸发ECU 的 MTRB 端（脚1，G 线）经转接接到发动机ECU 的 EPPM 引脚（94(B)）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e1.  
- **wired_to**: 燃油蒸发ECU 内发罐压力传感器的 SGND 端（脚2，BR 线）接到发动机ECU 的 PPMP 引脚（71(B)）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e1.  
- **wired_to**: 发罐压力传感器的 VOUT 端（脚3，B 线）接到发动机ECU 的 VCPP 引脚（70(B)）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e1.  
- **wired_to**: 发罐压力传感器的 VCC 端（脚4，Y 线）接到发动机ECU 的 CPMP 引脚（42(A)）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e1.  
- **wired_to**: 加速踏板位置传感器的 VCP2 端（脚1，L 线）接到发动机ECU 的 VCP2 引脚（58(A)）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e2.  
- **wired_to**: 加速踏板位置传感器的 VPA2 端（脚3，R 线）接到发动机ECU 的 VPA2 引脚（56(A)）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e2.  
- **wired_to**: 加速踏板位置传感器的 EPA2 端（脚2，O 线）接到发动机ECU 的 EPA2 引脚（60(A)）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e2.  
- **wired_to**: 加速踏板位置传感器的 VCPA 端（脚4，B 线）接到发动机ECU 的 VCPA 引脚（57(A)）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e2.  
- **wired_to**: 加速踏板位置传感器的 VPA 端（脚6，G 线）接到发动机ECU 的 VPA 引脚（55(A)）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e2.  
- **wired_to**: 加速踏板位置传感器的 EPA 端（脚5，Y 线）接到发动机ECU 的 EPA 引脚（59(A)）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e2.  
- **wired_to**: 发电机插接件 C18(B) 的脚3（B 端）以 L 线接到发动机ECU 的 ALT 引脚（50(B)），即发电量调节信号线。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e2.  
- **wired_to**: 凸轮轴正时油压控制电磁阀（C32 黑色）的脚1 以 W 线接到发动机ECU 的 OC1+ 引脚（100(B)）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e2.  
- **wired_to**: 凸轮轴正时油压控制电磁阀的脚2 以 B 线接到发动机ECU 的 OC1- 引脚（123(B)）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e2.  
- **wired_to**: 冷却液温度传感器（C4 黑色）的脚2 以 B 线接到发动机ECU 的 THW 引脚（97(B)）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e2.  
- **wired_to**: 冷却液温度传感器的脚1 以 P 线接到发动机ECU 的 ETHW 引脚（96(B)）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e2.  
- **wired_to**: 节气门体总成（C5）的 VTA1 端（脚1，Y 线）接到发动机ECU 的 VTA1 引脚（115(B)）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e2.  
- **wired_to**: 节气门体总成的 VC 端（脚5，B 线）接到发动机ECU 的 VCTA 引脚（67(B)）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e2.  
- **wired_to**: 节气门体总成的 VTA2 端（脚4，W-L 线）接到发动机ECU 的 VTA2 引脚（114(B)）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e2.  
- **wired_to**: 节气门体总成的 E2 端（脚3，P 线）接到发动机ECU 的 ETA 引脚（91(B)）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e2.  
- **wired_to**: 节气门体总成的 M+ 端（脚2，G 线）接到发动机ECU 的 M+ 引脚（42(B)），为节气门电机正极线。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e2.  
- **wired_to**: 节气门体总成的 M- 端（脚1，R 线）接到发动机ECU 的 M- 引脚（41(B)），为节气门电机负极线。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e2.  
- **wired_to**: 节气门电机 M+/M- 两根线外包屏蔽层，屏蔽层经 G-R 线接到发动机ECU 的 GE01 引脚（63(B)）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e2.  
- **wired_to**: 空气流量传感器的 +B 端经 V 线接到六边形汇流点，汇入页内横向的 B-R 公共电源母线。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e3.  
- **wired_to**: 空气流量传感器的 VG 端以 SB 线接到发动机ECU 的 VG 引脚（118(B)），为进气量信号线。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e3.  
- **wired_to**: 空气流量传感器的 E2G 端以 W 线接到发动机ECU 的 E2G 引脚（116(B)），为传感器地线。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e3.  
- **wired_to**: 空气流量传感器的 THA 端以 P 线接到发动机ECU 的 THA 引脚（65(B)），为进气温度信号线。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e3.  
- **wired_to**: 空气流量传感器的 E2 端以 Y 线接到发动机ECU 的 ETHA 引脚（88(B)），为进气温度传感器地线。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e3.  
- **wired_to**: 加热型氧传感器（1列2号，C22 深灰色）的 OX1B 端（脚3）以带屏蔽层的 W 线接到发动机ECU 的 OX1B 引脚（64(B)）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e3.  
- **wired_to**: 加热型氧传感器（1列2号）的 E2 端（脚4）以 BR 线接到发动机ECU 的 EX1B 引脚（87(B)）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e3.  
- **wired_to**: 加热型氧传感器（1列2号）的 HT1B 端（脚1）以 LG 线接到发动机ECU 的 HT1B 引脚（47(B)），为加热器控制端。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e3.  
- **wired_to**: 加热型氧传感器（1列2号）的 +B 端（脚2）直接接在页内横向 B-R 公共电源母线的右端下行处。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e3.  
- **wired_to**: 加热型氧传感器（1列1号，C15）的 A1A+ 端（脚3）以带屏蔽层的 L 线接到发动机ECU 的 A1A+ 引脚（112(B)）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e3.  
- **wired_to**: 加热型氧传感器（1列1号）的 A1A- 端（脚4）以带屏蔽层的 P 线接到发动机ECU 的 A1A- 引脚（113(B)）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e3.  
- **wired_to**: 加热型氧传感器（1列1号）的 HA1A 端以 G 线接到发动机ECU 的 HA1A 引脚（109(B)）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e3.  
- **wired_to**: 曲轴位置传感器（C20 黑色）的脚1 以 R 线接到发动机ECU 的 NE+ 引脚（122(B)）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e3.  
- **wired_to**: 曲轴位置传感器的脚2 以 Y 线接到发动机ECU 的 NE- 引脚（121(B)）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e3.  
- **wired_to**: 凸轮轴位置传感器（C31 黑色）的脚1 以 G-R 线接到发动机ECU 的 G2+ 引脚（99(B)）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e3.  
- **wired_to**: 凸轮轴位置传感器的脚2 以 BR 线接到发动机ECU 的 G2- 引脚（98(B)）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e3.  
- **wired_to**: 1号喷油器（C7）的脚2 以 B 线接到发动机ECU 的 #10 引脚（108(B)），由绿色箭头标示为控制信号方向。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e2, book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e3.  
- **wired_to**: 1号喷油器（C7）的脚1 以 W 线汇入各喷油器共用的 W 供电母线（红色供电箭头指向该线）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e3.  
- **wired_to**: 2号喷油器（C9）的脚2 以 R 线接到发动机ECU 的 #20 引脚（107(B)）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e2, book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e3.  
- **wired_to**: 2号喷油器（C9）的脚1 以 W 线汇入共用 W 供电母线。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e3.  
- **wired_to**: 3号喷油器（C8）的脚2 以 Y 线接到发动机ECU 的 #30 引脚（106(B)）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e2, book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e3.  
- **wired_to**: 3号喷油器（C8）的脚1 以 W 线汇入共用 W 供电母线。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e3.  
- **wired_to**: 4号喷油器（C10）的脚2 以 L 线接到发动机ECU 的 #40 引脚（105(B)）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e2, book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e3.  
- **wired_to**: 4号喷油器（C10）的脚1 以 W 线汇入共用 W 供电母线。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e3.  
- **wired_to**: 清除电磁阀（C6 VSV，黑色）的脚2 以 O 线接到发动机ECU 的 PRG 引脚（49(B)）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e2, book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e3.  
- **wired_to**: 清除电磁阀（C6 VSV）的脚1 以 W 线汇入共用 W 供电母线。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e3.  
- **wired_to**: 机油压力传感器（C17 黑色，单脚）的脚1 先以 BR 线经中继线连接器 CA2 转接为 B 线，再接到发动机ECU 的 PSW 引脚（53(A)），蓝色箭头标示传感信号流入方向。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e4.  
- **wired_to**: 1号爆震传感器（C30 灰色）的脚2 以带屏蔽层的 G 线接到发动机ECU 的 KNK1 引脚（110(B)），蓝色箭头标示信号流入方向；G/R 两线同属一组屏蔽线。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e4.  
- **wired_to**: 进气控制电磁阀（C33）的 VCV1 端（脚3）以 B 线接到发动机ECU 的 VCV1 引脚（103(B)）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e4.  
- **wired_to**: 进气控制电磁阀的 IACA 端（脚1）以 B-W 线接到发动机ECU 的 IACA 引脚（93(B)）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e4.  
- **wired_to**: 进气控制电磁阀的 EIA 端（脚2）以 L 线接到发动机ECU 的 EIA 引脚（126(B)）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e4.  
- **wired_to**: 进气控制电磁阀的 IAC+ 端（脚5）经中继线连接器 CA2 转接后以 L 线接到发动机ECU 的 IAC+ 引脚（33(A)）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e4.  
- **wired_to**: 进气控制电磁阀的 IAC- 端（脚4）经中继线连接器 CA2 转接（ECU 侧 W 线、电磁阀侧 G 线）接到发动机ECU 的 IAC- 引脚（52(A)）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e4.  
- **is_grounded_at**: 发动机ECU 的 EC 引脚（32(B)）以 B-W 线进入中继线连接器 A41(A)/A42(B) 的 18(A)，经连接器内部转接由 16(B) 引出后接到搭铁点 A3。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e4.  
- **is_grounded_at**: 发动机ECU 的 EOM 引脚（9(B)）以 W 线经中继线连接器 A41(A)/A42(B) 的 16(A)→16(B) 转接为 B-W 线后接到搭铁点 A3；图上 18(A) 与 16 脚柱之间画有内部虚线连接。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e4.  
- **is_grounded_at**: 发动机ECU 的 E02 引脚（44(B)）以 B-W 线垂直下行接到搭铁点 C4。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e4.  
- **is_grounded_at**: 发动机ECU 的 ME01 引脚（43(B)）以 B 线（图中粗黑线）折行接入搭铁点 C4。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e4.  
- **is_grounded_at**: 发动机ECU 的 E01 引脚（45(B)）以 B-W 线接入搭铁点 C6。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e4.  
- **is_grounded_at**: 发动机ECU 的 E03 引脚（86(B)）以 B 线折行接入搭铁点 C6。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e4.  
- **is_grounded_at**: 发动机ECU 的 E04 引脚（46(B)）以 W 线折行接入搭铁点 C6。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e4.  
- **is_grounded_at**: 发动机ECU 的 E1 引脚（104(B)）以 B-W 线接入搭铁点 C6。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e4.  
- **wired_to**: 1号点火线圈（C11）的 IGT1 端（脚3）以 W 线接到发动机ECU 的 IGT1 引脚（85(B)）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e4.  
- **wired_to**: 1号点火线圈的 IGF 端（脚2）以 W-L 线与 2/3/4 号线圈的 IGF 线在六边形汇流点并接后，接到发动机ECU 的 IGF1 引脚（81(B)）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e4.  
- **wired_to**: 2号点火线圈（C13）的 IGT2 端（脚3）以 G-R 线接到发动机ECU 的 IGT2 引脚（84(B)），其 IGF 端（W-L）并入上述共接汇流点。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e4.  
- **wired_to**: 3号点火线圈（C12）的 IGT3 端（脚3）以 G 线接到发动机ECU 的 IGT3 引脚（83(B)），其 IGF 端（W-L）并入共接汇流点。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e4.  
- **wired_to**: 4号点火线圈（C14）的 IGT4 端（脚3）以 LG 线接到发动机ECU 的 IGT4 引脚（82(B)），其 IGF 端（W-L）并入共接汇流点。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e4.  
- **wired_to**: 钥匙发射ECU 的 EFI0 端（脚13）以 L 线经中继线连接器 AE5 转接为 Y 线后接到发动机ECU 的 IMI 引脚（11(A)）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e4.  
- **wired_to**: 钥匙发射ECU 的 ELI1 端（脚12）以 G 线经中继线连接器 AE5 转接（仍为 G 线）接到发动机ECU 的 IMO 引脚（10(A)）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e4.  
- **supplies_power_to**: 7.5A AM1 保险丝（BAT 侧）经接点 4(11) 以 O 线接到点火开关 E23 的 AM1 端。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e4.  
- **wired_to**: 点火开关 E23 的 ST1 端（脚3）以 GR 线经中继线连接器 EA1（脚6）转接后继续延伸；远端（启动联锁网络一侧）未逐段读清。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e4.  
- **supplies_power_to**: 10A IGN 保险丝（BAT 侧）经 9(IG) 接点、Y 线与 12(3F)/12(3K) 转接点接到发动机ECU 的 IGSW 引脚（28(A)）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e3, book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e5.  
- **wired_to**: 3号风扇继电器以 R 线接到发动机ECU 的 FANL 引脚（21(A)）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e4.  
- **wired_to**: 1、2号风扇继电器以 W 线接到发动机ECU 的 FANH 引脚（22(A)）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e4.  
- **wired_to**: 空挡位开关 C1(B) 的 5(B) 端以 W 线（标注 A/T）汇入启动联锁六边形汇流点，该汇流点另经 LG 线、中继线连接器 CA2、V 线接到发动机ECU 的 STA 引脚（48(A)）；汇流点同时汇集一路 R(M/T) 线。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e4.  
- **wired_to**: 离合器启动开关 A22（黑色，2 脚）的脚2 以 G 线（标注 M/T）经中继线连接器 CA3 下行，脚1 接 R(M/T) 联锁线；CA3 之后的远端未读清。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e4.  
- **wired_to**: 发动机ECU 的 NSW 引脚（52(B)）以 SB 线（标注 A/T）经中继线连接器 CA2 向上引出；远端未读清。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e4.  
- **wired_to**: 发动机ECU 的 STP 引脚（36(A)）以 W 线向上引出；上游来源未读清（邻近 A19 驻车制动开关与启动联锁网络）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e4, book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e5.  
- **wired_to**: 发动机ECU 的 ST1- 引脚（35(A)）以 GR 线向上引出；上游来源未读清。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e4, book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e5.  
- **wired_to**: A19 驻车制动开关为四端子开关：1-2 端子之间画有电阻，3-4 端子之间为联动触点（虚线相连），其插接件面板为 A19 蓝色（4 脚）；脚2 接橙色（R）线、脚3 接 B 线，脚1/脚4 向下引出，远端未读清。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e4, book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e5.  
- **wired_to**: ST 继电器位于启动联锁电路中，处于 A/T 与 M/T 启动允许分支的汇合区域；其线圈与触点的具体接线未逐段读清。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e4.  
- **wired_to**: 发动机ECU 的 CANH 引脚（41(A)）以 B 线接入 CAN 总线，经中继线连接器（A40(A)/E41(B)、E42(A)/E43(B)/E62(G) 等）与驻车控制ECU 的 CANH 侧引脚（11(A)、25(A)）相连。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e4, book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e5.  
- **wired_to**: 发动机ECU 的 CANL 引脚（49(A)）以 W 线接入 CAN 总线，与驻车控制ECU 的 CANL 侧引脚相连（对侧具体引脚号未读清）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e4, book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e5.  
- **wired_to**: 发动机ECU 的 TACH 引脚（15(A)）以 B 线经中继线连接器 AE5（脚6）接到 E10 数据连接器一侧（对应其 TAC 标注引脚）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e3, book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e5.  
- **wired_to**: 发动机ECU 的 TC 引脚（27(A)）以 P 线经中继线连接器 AE5（脚12）接到 E10 数据连接器的 TC 侧引脚。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e3, book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e5.  
- **wired_to**: 发动机ECU 的 SPD 引脚（8(A)）以 L 线经中继线连接器 AE5（脚14）向上引出，方向指向组合仪表一侧；终点未读清。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e3, book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e5.  
- **wired_to**: 四个车轮速度传感器（标注为速度传感器）的信号对 FL+/FL-、FR+/FR-、RL+/RL-、RR+/RR- 分别以 LG/V、P/L、R/L、B/W 线进入驻车控制ECU（连接器代号 A25(C)/A26(A)/A60(B)）的 (A)/(B)/(C) 三排引脚。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e5.  
- **wired_to**: 驻车控制ECU 的 SP1 信号以点线连至 12(B)(*2)、33(B)(*3)、23(C)(*4) 三个引脚，属随配置变化的内部连线；(*2)(*3)(*4) 注释的图例文字在本页瓦片中未找到。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e5.  
- **wired_to**: 10A STOP 保险丝（BAT 侧）经 8(IG) 接点以 R 线下行；其下行终点未读清。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p8:e3.  
- **supplies_power_to**: BAT 侧 30A EFI MAIN 保险丝输出经接点（1）与 12(1E) 等转接点引至 EFI 继电器触点一侧。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e1.  
- **supplies_power_to**: BAT 侧 20A A/F 保险丝经接点 2(A) 向空燃比继电器触点侧供电。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e1.  
- **supplies_power_to**: BAT 侧 10A IG2 保险丝输出经接点向 IG2 继电器供电。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e1.  
- **supplies_power_to**: BAT 侧 20A ST AM2 保险丝以 B(*2) 线接点火开关 E23 的 AM2 端。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e1.  
- **supplies_power_to**: BAT 侧 7.5A AM1 保险丝经接点 4(1) 以 O(*2) 线接点火开关 E23 的 AM1 端。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e1.  
- **supplies_power_to**: BAT 侧 7.5A AM2 保险丝输出以 Y(*1) 线经转接接到车身ECU 的 AM2 引脚（4(A)）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e1.  
- **supplies_power_to**: 10A IGN 保险丝（点火开关处于 IG 位置时通电）经 9(IG) 接点、Y 线与 12(3F) 转接接到发动机ECU 的 IGSW 引脚。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e2.  
- **supplies_power_to**: BAT 侧 10A STOP 保险丝经 8(IG) 接点以 B 线接 A19 制动灯开关一侧。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e2.  
- **wired_to**: 点火开关 E23 画有 AM1/ACC/IG1/ST1/AM2/IG2/ST2 七组触点；其中 ACC/IG1/ST1/ST2 的引出线未逐段读清。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e1.  
- **wired_to**: 车身ECU 引脚排可辨：AM1（6(B)，L(*1) 线）、AM2（4(A)，Y(*1) 线）、IG2D（11(A)，LG(*1) 线）、STR2（6(D)，V(*1) 线）、STR（8(B)，G 线）；另有 ACCR/STSW/CANL/CANH/TACH 标签（P(*1)/GR(*1) 等线），其后段脚号未读清。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e1, book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e2.  
- **wired_to**: 启动切断继电器与 ST 继电器、车身ECU 的 STR/STSW/ACCR 引脚同处智能钥匙启动允许电路（*1 配置）；各端子逐段接线未读清。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e1.  
- **wired_to**: 燃油蒸发ECU 的 VGND 端（脚8，W 线）经 NA1 与 CA2 转接接到发动机ECU 的 VPMP 引脚（42(A)）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e2.  
- **wired_to**: 发罐压力传感器的 SGND 端（脚2，BR 线）经转接接到发动机ECU 的 EPPM 引脚（76(B)）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e2.  
- **wired_to**: 发罐压力传感器的 VOUT 端（脚3，B 线）经转接接到发动机ECU 的 PPMP 引脚（77(B)）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e2.  
- **wired_to**: 发罐压力传感器的 VCC 端（脚4，Y 线）经转接接到发动机ECU 的 VCPP 引脚（75(B)）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e2.  
- **wired_to**: 燃油蒸发ECU 的 MTRB 端（脚1，G 线）经转接接到发动机ECU 的 MPMP 引脚（34(A)）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e2.  
- **wired_to**: 燃油蒸发ECU 的 MGND 端（脚6，W-B 线）与排气阀的 VLVB 端（脚9，GR 线）引出方向可辨，但远端去向未读清。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e2.  
- **wired_to**: 空气流量传感器的 E2G 端以 LG 线接到发动机ECU 的 E2G 引脚（73(B)）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e2.  
- **wired_to**: 空气流量传感器的 VG 端以 L-B 线接到发动机ECU 的 VG 引脚（72(B)），为进气量信号线。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e2.  
- **wired_to**: 空气流量传感器的 THA、E2 端分别以 P、G-R 线接到发动机ECU 的 THA、ETHA 引脚，为进气温度信号与地线。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e2.  
- **wired_to**: 曲轴位置传感器 C50 以带屏蔽层的 G 线接到发动机ECU 的 NE+ 引脚（110(B)，小字）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e2, book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e4.  
- **wired_to**: 加热型氧传感器（2列2号）C51 的 OX2B、E2、HT2B 引脚经屏蔽线接到发动机ECU 的 OX2B、EX2B、HT2B 对应引脚。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e4.  
- **wired_to**: 加热型氧传感器（1列2号）C52 的 OX1B、HT1B、E2 引脚经屏蔽线接到发动机ECU 的 OX1B、HT1B、EX1B 对应引脚。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e4.  
- **wired_to**: C51 与 C52 的 +B 引脚均有引出线，但馈电来源未读清（疑与空燃比继电器输出相关，未证实）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e4.  
- **wired_to**: 加热型氧传感器（1列1号）C15 的 A1A+（脚3，L 线）、A1A-（脚4，P 线）、HA1A（脚1，G 线）以屏蔽线接到发动机ECU 的 A1A+（93(B)）、A1A-（116(B)）、HA1A（109(B)）引脚。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e5.  
- **wired_to**: C15 的 +B 引脚（脚2）以 W 线向下汇入图中带 (D) 圈号标注的横向母线；该母线的性质与起点未读清。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e5.  
- **wired_to**: 加热型氧传感器（2列1号）C35 的 A2A+（脚3，BR 线）、A2A-（脚4，Y 线）、HA2A（脚1，B-W 线）以屏蔽线接到发动机ECU 的 A2A+（120(B)）、A2A-（119(B)）、HA2A（109(B)）引脚。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e5.  
- **wired_to**: C35 的 +B 引脚（脚2）以 B 线向下汇入横向母线（与 C15 的 +B 汇流方式类似）；母线起点未读清。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e5.  
- **wired_to**: 1号爆震传感器 V1 经 CV1 转接与屏蔽线接到发动机ECU 的 KNK1 引脚（95(B)，R 线）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e5.  
- **wired_to**: 2号爆震传感器 V2 经 CV1 转接与屏蔽线接到发动机ECU 的爆震信号引脚（EKNK 94(B) 一侧，G 线可见）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e5.  
- **wired_to**: VVT传感器（1列进气侧）C41 的 WV1+、WV1-、VC 引脚接到发动机ECU 的 WV1+（69(B)）、WV1-（92(B)）、VCV1（115(B)）引脚。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e5.  
- **wired_to**: VVT传感器（2列进气侧）C45 的 WV+、WV-、VC 引脚接到发动机ECU 的 WV2+（67(B)）、WV2-（90(B)）、VCV2（113(B)）引脚。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e5.  
- **wired_to**: VVT传感器（1列排气侧）C40 的 EV1+、EV1-、VC2 引脚接到发动机ECU 的 EV1+（68(B)）、EV1-（91(B)）、VCE1（114(B)）引脚。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e5.  
- **wired_to**: VVT传感器（2列排气侧）C44 的 EV2+、EV2-、VC2 引脚接到发动机ECU 的 EV2+（66(B)）、EV2-（89(B)）及 VCE2 引脚。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e5.  
- **wired_to**: 凸轮轴正时机油控制电磁阀（右排气侧）C42 的两根线接到发动机ECU 排气侧 OCV 控制引脚（OE1+（12(B)）、OE1-（10(B)）小字可辨）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e5.  
- **wired_to**: 凸轮轴正时机油控制电磁阀（左排气侧）C46 的两根线接到发动机ECU 的 OE2+、OE2- 引脚。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e5.  
- **wired_to**: 凸轮轴正时机油控制电磁阀（右进气侧）C43 的两根线接到发动机ECU 的 OC1+、OC1- 引脚。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e5.  
- **wired_to**: 凸轮轴正时机油控制电磁阀（左进气侧）C47 的两根线接到发动机ECU 的 OC2+、OC2- 引脚。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e5.  
- **wired_to**: 1缸喷油器 C7 的控制线接到发动机ECU 的 #10 引脚（45(B)，小字）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e2, book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e4.  
- **wired_to**: 2缸喷油器 C9 的控制线接到发动机ECU 的 #20 引脚（44(B)，小字）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e2, book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e4.  
- **wired_to**: 3缸喷油器 C8 的控制线接到发动机ECU 的 #30 引脚（43(B)，小字）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e2, book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e4.  
- **wired_to**: 4缸喷油器 C10 的控制线接到发动机ECU 的 #40 引脚（42(A)，小字）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e2, book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e4.  
- **wired_to**: 5缸喷油器 C36 的控制线接到发动机ECU 的 #50 引脚（脚号小字疑为 76(B)，与上半区 EPPM 疑似重号，置信低）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e2.  
- **wired_to**: 6缸喷油器 C31 的控制线接到发动机ECU 的 #60 引脚（脚号小字疑为 77(B)，与上半区 PPMP 疑似重号，置信低）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e2.  
- **wired_to**: 1缸喷油器 C7 的脚1 以 W 线汇入六缸喷油器共用的 W 供电母线。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e4.  
- **wired_to**: 2缸喷油器 C9 的脚1 以 W 线汇入共用 W 供电母线。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e4.  
- **wired_to**: 3缸喷油器 C8 的脚1 以 W 线汇入共用 W 供电母线。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e4.  
- **wired_to**: 4缸喷油器 C10 的脚1 以 W 线汇入共用 W 供电母线。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e4.  
- **wired_to**: 5缸喷油器 C36 的脚1 以 W 线汇入共用 W 供电母线。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e4.  
- **wired_to**: 6缸喷油器 C31 的脚1 以 W 线汇入共用 W 供电母线。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e4.  
- **wired_to**: 发罐清除电磁阀 C6（脚1 侧为 G-R 线可辨）经汇流点与转接接到发动机ECU 的 PRG 引脚（108(B)，V 线）一侧。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e2.  
- **wired_to**: C24 VSV电磁阀（另一只标签小字未读清的电磁阀与其并列）经 B/W-L 等线接到发动机ECU 的 ACIS（107(B)）、ACM（42(B)）引脚一带。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e2.  
- **wired_to**: 冷却液温度传感器 C4 的脚2 以 B 线接到发动机ECU 的 THW 引脚（79(B)），脚1 以 P 线接到 ETHW 引脚（78(B)）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e5.  
- **wired_to**: 节气门体总成 C5 的 VTA1（脚1，Y 线）、VC（脚2，B 线）、VTA2（脚3，W-L 线）、E2（脚4，P 线）分别接到发动机ECU 的 VTA1（98(B)）、VCTA（96(B)）、VTA2（99(B)）、ETA（97(B)）引脚。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e5.  
- **wired_to**: 节气门电机 M+（脚5，G 线）与 M-（脚6，R 线）接到发动机ECU 的 M+（19(B)）与 M- 引脚（脚号两处读数不一，疑为 18(B)，置信中等）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e5.  
- **wired_to**: 节气门电机 M+/M- 两根线外包屏蔽层；屏蔽层引出线的去向未读清。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e3.  
- **wired_to**: 加速踏板位置传感器 A17 的六根线（L、O、B、Y、G、R）分别接到发动机ECU 的 VCP2、EPA2、VCPA、EPA、VPA、VPA2 引脚（个别脚号如 58(A)、60(A) 小字可辨）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e5.  
- **wired_to**: 1缸点火线圈 C11 的 IGT 端接到发动机ECU 的 IGT1 引脚（脚号未读清）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e5, book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e6.  
- **wired_to**: 2缸点火线圈 C13 的 IGT 端接到发动机ECU 的 IGT2 引脚（脚号未读清）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e5, book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e6.  
- **wired_to**: 3缸点火线圈 C12 的 IGT 端接到发动机ECU 的 IGT3 引脚（38(B)，小字）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e5, book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e6.  
- **wired_to**: 4缸点火线圈 C14 的 IGT 端接到发动机ECU 的 IGT4 引脚（37(B)，小字）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e5, book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e6.  
- **wired_to**: 5缸点火线圈 C38 的 IGT 端接到发动机ECU 的 IGT5 引脚（36(B)，小字）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e6.  
- **wired_to**: 6缸点火线圈 C39 的 IGT 端接到发动机ECU 的 IGT6 引脚（脚号未读清）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e6.  
- **wired_to**: 六只点火线圈的 IGF 引脚线在汇流点并接后接到发动机ECU 的 IGF1 引脚（106(B)，小字）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e5, book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e6.  
- **wired_to**: 四个车轮速度传感器的信号对 FL+/FL-、FR+/FR-、RL+/RL-、RR+/RR- 以 LG/V、P/L、R/L、B/W 线进入 ABS ECU（A25(C)/A26(A)/A60(B)）的 (A)/(B)/(C) 三排引脚（(A) 排 18/4/3/17/20/6/5/19、(B) 排 5/6/10/9/7/27/29/8、(C) 排 5/6/10/9/7/17/19/8）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e6.  
- **wired_to**: ABS ECU 的 CANH/CANL 引脚（11(A)/25(A)，标签与引脚的逐一对位未读清）接入 CAN 总线，经 E42(A)/E43(B)/E44(C)/E62(G) 与 A40(A)/E41(B) 等中继线连接器与发动机ECU 的 CANH/CANL（41(A)/49(A)，小字）相连。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e6.  
- **wired_to**: ABS ECU 的 SP1 信号以点线连至带 (*2)/(*3)/(*4)/(*5) 配置注释的引脚（12(A)? 等小字）；注释图例 *3 带 VSC 系统（TMC Made）、*4 带 VSC 系统（TMMK Made）、*5 不带 VSC 系统在页内可读。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e4, book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e6.  
- **wired_to**: 组合仪表 F1(A)/F2(B) 内画有发动机转速表、冷却液温度表、里程表、MULTI.LCD、蜂鸣器、微处理器、DRIVE.IC、CAN总线连接器与故障指示灯；其电源侧接 10A MPX-B、10A DOME、7.5A GAUGE NO.2 等保险丝，具体引脚小字未逐个读清。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e4, book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e6.  
- **wired_to**: 动力转向油压开关 C17 以 B 线接到发动机ECU 的 PSW 引脚（70(B)）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e6.  
- **wired_to**: 钥匙发射ECU E15 的 EFI0/ELI1 端经 AE5 转接（L/G 线，带 *1/*2 变体标注）接到发动机ECU 的 IMI/IMO 引脚（脚号未读清）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e5, book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e6.  
- **wired_to**: 智能钥匙链相关：E50 ID代码盒、E15 钥匙发射ECU 与 C56 发射ECU 之间画有 1C 系列转接点、CAN+/CAN- 引脚及 L(*1)/G(*1)/L(*2)/G(*2) 变体线；逐段接线未读清。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e3, book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e4, book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e5.  
- **wired_to**: 冷却风扇ECU 出现在组合仪表区附近，可见两根引出线（其中一根为 G 线）经转接外引；具体接线未读清。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e4, book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e6.  
- **wired_to**: 车身ECU 的 CANL/CANH/TACH 一侧有 B(*1)/B/W/W-B/GR 横向线与 (A)(B)(C) 圈号标注向页右缘延伸；远端系统未读清。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e2.  
- **wired_to**: A43 中继线连接器出现在喷油器线束中（可见 BR(*2)、Y(*1) 等线穿过）；具体穿线引脚未读清。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e3.  
- **wired_to**: A58(A)/E40(B) 中继线连接器出现于点火/启动电路区（6(B) 等引脚可见）；具体穿线未读清。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e1.  
- **wired_to**: A41(A)/A42(B) 中继线连接器在本页多处出现（含 8(A)/9(A) 穿接 BATT 馈电、10(CA3) 附近穿接等）；逐处穿线未读清。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e1, book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e2, book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e6.  
- **wired_to**: A40(A)/E41(B) 中继线连接器画有 2/6/8（A 侧）与 4/10（B 侧）引脚及内部虚线；穿接线内容未读清。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e6.  
- **wired_to**: E42(A)/E43(B)/E44(C)/E62(G) 中继线连接器画有 2(G)/6(G) 与 2(A)/1(A)/2(B)/10(B) 引脚，并有 14/13 与 FE3 相关转接；CAN 线经此穿接，逐段路由未读清。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e6.  
- **wired_to**: C57 中继线连接器在本页两处出现：一处在 ECU 搭铁汇流区，另一处带 15(EAT) 引脚标注；具体穿线未读清。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e5, book:144Tg2v0fgnu-b_n6hAXE8UMVtUUyfif8:ev:p9:e6.  
