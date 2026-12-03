# Automotive book knowledge (canonical-derived)

Source: `book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_`

Review: `GENERATED_REVIEW_PENDING`

This is an original summary, not a reproduction of source text; scope and evidence follow each claim.

- **defined_as**: VTEC的中文全称为可变气门正时和升程电子控制系统，书中称其为本田的专有技术。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p5:e1.  
  Applicability: `{"engine":null,"make":"Honda","model":"本田车系"}`  
- **adjusts_valvetrain_by_parameters**: 发动机的转速、负荷、冷却液温度等运行参数发生变化时，VTEC会对配气正时与气门升程作相应调整，让发动机不论在高速区还是低速区都能获得最高效率。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p5:e1.  
  Applicability: `{"engine":null,"make":"Honda","model":"本田车系"}`  
- **has_structure**: 在VTEC系统里，进气凸轮轴设有三个凸轮面，每一个各自对应并顶动摇臂轴上的一个摇臂（共三个）。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p5:e1.  
  Applicability: `{"engine":null,"make":"Honda","model":"本田车系"}`  
- **forms_operating_mode**: 当发动机转速或负荷较低时，三个摇臂彼此并不相连，主摇臂与辅摇臂各自驱动一个进气门，两门的开启时刻和升程因此不相同，这就是低速模式。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p5:e1.  
  Applicability: `{"engine":null,"make":"Honda","model":"本田车系"}`  
- **idle_behavior_in_low_speed_mode**: 低速工作模式下，中间的高速摇臂不顶动气门，只在摇臂轴上做无效的运动（该句自p0005行末跨页续至p0006行首）。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p5:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p6:e1.  
  Applicability: `{"engine":null,"make":"Honda","model":"本田车系"}`  
- **receives_and_processes_sensor_parameters**: 随着转速持续升高，负荷、转速、车速、冷却液温度等被发动机各传感器测得的参数被送入ECM/PCM，由它进行分析和处理。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p6:e1.  
  Applicability: `{"engine":null,"make":"Honda","model":"本田车系"}`  
- **triggers_high_speed_switch**: 当需要变换为高速工作模式时，ECM/PCM发出一个信号打开摇臂轴控制电磁阀（VTEC电磁阀），使压力机油进入摇臂轴内顶动VTEC切换活塞。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p6:e1.  
  Applicability: `{"engine":null,"make":"Honda","model":"本田车系"}`  
- **connects_rockers_into_high_speed_mode**: VTEC切换活塞被压力机油顶动后，使三只摇臂连接成一体，两只气门都按高速模式工作。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p6:e1.  
  Applicability: `{"engine":null,"make":"Honda","model":"本田车系"}`  
- **triggers_return_to_low_speed**: 发动机转速下降到需要再次改变气门正时时，ECM/PCM会重新发出信号让VTEC电磁阀打开；压力机油随之泄掉，气门便重新按低速模式工作。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p6:e1.  
  Applicability: `{"engine":null,"make":"Honda","model":"本田车系"}`  
- **depicted_low_speed_layout**: 图1-1以结构剖视与油路示意展示了低速工作模式的构成：两个低升程凸轮、三个进气摇臂、VTEC切换活塞与回位弹簧，压力机油来自机油泵并经摇臂轴控制电磁阀（阀芯）控制。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p5:e2.  
  Applicability: `{"engine":null,"make":"Honda","model":"本田车系"}`  
- **depicted_high_speed_layout**: 图1-2展示高速工作模式：由高升程凸轮驱动，压力机油自机油泵经摇臂轴控制电磁阀进入摇臂轴，VTEC切换活塞移动将三只摇臂连为一体。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p6:e3.  
  Applicability: `{"engine":null,"make":"Honda","model":"本田车系"}`  
- **defined_as_composition**: i-VTEC系统是在VTEC系统的基础上增加一个称为VTC（Variable Timing Control，可变正时控制）的装置——一组进气门凸轮轴正时可变控制机构，即i-VTEC=VTEC+VTC。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p6:e2.  
  Applicability: `{"engine":null,"make":"Honda","model":"本田车系"}`  
- **controls_exhaust_valve_timing_overlap**: 采用i-VTEC后，排气阀门的正时与开启的重叠时间是可变的，由VTC控制。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p6:e2.  
  Applicability: `{"engine":null,"make":"Honda","model":"本田车系"}`  
- **composed_of**: VTC系统由VTC作动器、VTC油压控制阀、各种传感器以及ECM/PCM组成（图1-3）。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p6:e2.  
  Applicability: `{"engine":null,"make":"Honda","model":"本田车系"}`  
- **varies_cam_phase_continuously_by_pcm_signal**: VTC作动器与VTC油压控制阀根据ECM/PCM的信号产生动作，使进气凸轮轴的相位连续变化。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p6:e2.  
  Applicability: `{"engine":null,"make":"Honda","model":"本田车系"}`  
- **raises_engine_power**: 书中称VTC令气门重叠时间更加精确、保证进排气门的最佳重叠时间，可将发动机功率提高20%。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p6:e2.  
  Applicability: `{"engine":null,"make":"Honda","model":"本田车系"}`  
- **adaptively_cooperates_with_vtec_in_three_regions**: VTC系统的导入使气门配气相位能够“智能化地”适应发动机负荷的改变；VTC在发动机运转过程中配合VTEC系统，主要运用在三个方面。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p6:e2.  
  Applicability: `{"engine":null,"make":"Honda","model":"本田车系"}`  
- **region_1_idle_and_lean_burn**: 在最佳怠速/稀薄燃烧区域内，VTC系统停止作用，此时气门重叠角最小；由于VTEC的作用产生强大的涡流，使发动机怠速工作稳定。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p6:e2.  
  Applicability: `{"engine":null,"make":"Honda","model":"本田车系"}`  
- **region_2_fuel_economy_and_emission**: 在最佳油耗、排气控制区域内，VTEC发挥作用产生强大涡流使可燃混合气混合更加均匀，同时VTC的作用使气门重叠角加大，将部分废气重新吸入气缸，起到EGR的作用，以此达到最佳油耗和排气控制（句自p0006跨页续至p0007）。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p6:e2, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p7:e2.  
  Applicability: `{"engine":null,"make":"Honda","model":"本田车系"}`  
- **region_3_torque_control**: 在最佳转矩控制区域内，通过VTC的控制以最适当的气门重叠角，同时配合VTEC系统的作用，使发动机的输出转矩最大限度地提高。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p7:e2.  
  Applicability: `{"engine":null,"make":"Honda","model":"本田车系"}`  
- **depicted_vtc_oil_and_electric_layout**: 图1-3展示了VTC的油路与电路构成：机油泵经VTC滤网向VTC油控制电磁阀供油，电磁阀分配推进油压与延迟油压至VTC作动器（内有推进器、延迟器、叶片），另设排放油口；ECM/PCM根据各种传感器信号控制电磁阀并与凸轮轴位置传感器连接。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p7:e1.  
  Applicability: `{"engine":null,"make":"Honda","model":"本田车系"}`  
- **composed_of**: 电子节气门控制系统由节气门电动机、节气门位置（TP）传感器A/B、加速踏板位置（APP）传感器A/B、电子节气门控制系统（ETCS）控制继电器及ECM/PCM组成（图1-4）。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p7:e2.  
  Applicability: `{"engine":null,"make":"Honda","model":"本田车系"}`  
- **regulates_intake_air**: 电子节气门控制系统主要靠节气门位置传感器检测节气门开了多大，同时结合车内加速踏板位置（APP）传感器A/B传来的信号配合工作，从而控制进入气缸的空气量。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p7:e2.  
  Applicability: `{"engine":null,"make":"Honda","model":"本田车系"}`  
- **depicted_wiring_layout**: 图1-4示出ETCS电路连接关系：APP传感器A/B与TP传感器A/B分别经电源/信号/接地线接入ECM/PCM，节气门电动机由ETCSM+与ETCSM-两线驱动，系统还有IG1(ETCS)电源、PGM/ETCS接地，并接收来自发动机其他传感器与来自巡航控制继电器的信号。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p8:e1.  
  Applicability: `{"engine":null,"make":"Honda","model":"本田车系"}`  
- **function**: 进气歧管调节控制系统主要用来调节发动机功率，通过打开和关闭进气歧管调节（IMT）作动器来实现控制（图1-5）。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p7:e2.  
  Applicability: `{"engine":null,"make":"Honda","model":"本田车系"}`  
- **torque_characteristic_by_valve_state**: 工作时，当IMT阀关闭时，发动机低速运转时转矩较高；当IMT阀打开时，发动机高速运转时的转矩较高。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p7:e2.  
  Applicability: `{"engine":null,"make":"Honda","model":"本田车系"}`  
- **reports_valve_position_to_pcm**: 进气歧管调节阀作动器包括一个测试IMT阀位置、并将该信号发送至ECM/PCM的传感器。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p7:e2.  
  Applicability: `{"engine":null,"make":"Honda","model":"本田车系"}`  
- **depicted_actuator_parts**: 图1-5展示进气歧管上的IMT阀与进气歧管调节(IMT)作动器，作动器内部标注有磁铁与电动机两个部件。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p8:e3.  
  Applicability: `{"engine":null,"make":"Honda","model":"本田车系"}`  
- **composed_of**: 废气再循环控制系统采用电控EGR系统，主要由EGR阀、EGR阀位置传感器、EGR管以及发动机控制单元（ECM/PCM）组成（图1-6）。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p8:e2.  
  Applicability: `{"engine":null,"make":"Honda","model":"本田车系"}`  
- **controls_egr_valve_by_ideal_opening_map**: EGR阀工作时，ECM/PCM根据存储器内的不同条件下理想的EGR阀开度控制EGR阀。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p8:e2.  
  Applicability: `{"engine":null,"make":"Honda","model":"本田车系"}`  
- **closed_loop_correction**: EGR阀位置传感器检测EGR阀的开度并送至ECM/PCM；ECM/PCM将此开度与根据输入信号计算出的理想开度比较，如有不同，将减小EGR阀的电流、减小施加到EGR阀的真空度，使EGR再循环的废气量改变。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p8:e2.  
  Applicability: `{"engine":null,"make":"Honda","model":"本田车系"}`  
- **depicted_gas_recirculation_path**: 图1-6示出EGR再循环路径：排气经排气歧管、EGR管与EGR阀引入进气歧管，图中还标注三元催化转化器(TWC)、节气门体、空气滤清器、EGR阀位置传感器及ECM/PCM的连接关系。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p9:e1.  
  Applicability: `{"engine":null,"make":"Honda","model":"本田车系"}`  
- **composed_of**: 燃油蒸发排放控制系统采用电控EVAP系统，主要由EVAP双通阀、EVAP活性炭罐、EVAP活性炭罐净化阀、EVAP管以及ECM/PCM组成（图1-7）。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p8:e4.  
  Applicability: `{"engine":null,"make":"Honda","model":"本田车系"}`  
- **function_store_and_purge**: EVAP系统的用途是尽可能降低排到大气中的燃油蒸气量：燃油蒸气先暂时被EVAP活性炭罐吸附储存，之后再经净化送去发动机烧掉。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p8:e4.  
  Applicability: `{"engine":null,"make":"Honda","model":"本田车系"}`  
- **composed_of_hose_routing**: 曲轴箱强制通风系统（PCV）主要由PCV软管、PCV阀组成；一般一条PCV软管接通空气滤清器至气门室盖，另一条接通PCV阀至进气歧管（图1-8）。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p8:e4.  
  Applicability: `{"engine":null,"make":"Honda","model":"本田车系"}`  
- **structure_and_location**: PCV阀由柱塞式阀门和弹簧构成，位于进气歧管的一侧。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p10:e2.  
  Applicability: `{"engine":null,"make":"Honda","model":"本田车系"}`  
- **vacuum_determines_blowby_flow**: PCV阀是否打开、开多大，取决于进气歧管的真空度；而重新被吸入进气歧管参与燃烧的窜气混合气有多少，又由PCV阀的开闭状态和开启程度决定。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p10:e2.  
  Applicability: `{"engine":null,"make":"Honda","model":"本田车系"}`  
- **depicted_flow_legend**: 图1-8以图例标注两种流向：黑色箭头表示窜缸水蒸气，白色箭头表示新鲜空气，并标出两条PCV软管与PCV阀（局部放大）的位置。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p10:e1.  
  Applicability: `{"engine":null,"make":"Honda","model":"本田车系"}`  
- **install_location_and_wiring**: 能源管理系统在蓄电池上增加了电流传感器（图1-9），安装在蓄电池的负极，带有2根连接端子：一端的电线为传感器提供电源，另一端的电线向ECM/PCM发送数据。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p10:e2.  
  Applicability: `{"engine":null,"make":"Honda","model":"本田车系"}`  
- **adjusts_generator_voltage**: ECM/PCM根据蓄电池传感器的数据向发电机下达充电指令，通过此数据连接线可控制发电机电压在12.5~14.5V之间进行调整，增减以0.1V为单位。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p10:e2.  
  Applicability: `{"engine":null,"make":"Honda","model":"本田车系"}`  
- **battery_benefit**: 行驶方式不规范带来的蓄电池故障可以靠EMS系统减轻；另一方面，让蓄电池始终保持一定的电量，也有助于延长其使用寿命。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p10:e2.  
  Applicability: `{"engine":null,"make":"Honda","model":"本田车系"}`  
- **tracks_charge_state_periodically**: EMS采用的蓄电池传感器可定期追踪调查蓄电池的整体充电状态（EMS主要功能之一）。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p10:e2.  
  Applicability: `{"engine":null,"make":"Honda","model":"本田车系"}`  
- **records_key_off_current_consumption**: 根据ECM/PCM，EMS可记录最近5次行驶周期内钥匙关闭状态下的电流消耗状况（EMS主要功能之二）。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p10:e2.  
  Applicability: `{"engine":null,"make":"Honda","model":"本田车系"}`  
- **raises_dtc_on_fault**: EMS在发生不良故障时会出现故障码并显示其故障内容（EMS主要功能之三）。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p10:e2.  
  Applicability: `{"engine":null,"make":"Honda","model":"本田车系"}`  
- **defined_as**: 主动噪声控制（ANC）系统又有有源噪声控制、有源消声、有源降噪等叫法；其原理是借助附加的声源，在特定区域里有目的地制造出起抵消作用的声信号，以此抑制原来的声音。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p11:e1.  
  Applicability: `{"engine":null,"make":"Honda","model":"本田车系"}`  
- **composed_of**: ANC系统由ANC-ECU、误差信号传感器、初级声源传感器和扬声器四个部分构成；扬声器发出很小的声音，用来抵消发动机的噪声（图1-10）。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p11:e1.  
  Applicability: `{"engine":null,"make":"Honda","model":"本田车系"}`  
- **composed_of_and_control_chain**: 主动控制发动机支座（ACM）系统由前、后主动控制支座和ACM-ECU控制单元组成（图1-11）；工作时两个支座都由ACM-ECU控制单元进行控制，ACM-ECU从ECM/PCM接收信号。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p11:e3.  
  Applicability: `{"engine":null,"make":"Honda","model":"本田车系"}`  
- **structure**: 主动控制支座属于充液式发动机支座，上部为密封的液体室，下部为由线性电磁阀驱动的室（图1-12）；线性电磁阀、柱塞总成、支座橡胶和振动板等是其主要部件。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p11:e3.  
  Applicability: `{"engine":null,"make":"Honda","model":"本田车系"}`  
- **counter_phase_vibration_mechanism**: 主动控制支座在工作时受ACM-ECU控制：电磁阀被驱动后，柱塞随之移动，对密封液体交替加压与减压；这一动作的相位与发动机振动相反，因而传到车身的发动机振动得以减弱。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p11:e3.  
  Applicability: `{"engine":null,"make":"Honda","model":"本田车系"}`  
- **principle_outside_first**: 诊断原则（1）为先外后里：发动机发生故障后，应先排查电子控制系统以外那些可能出问题的部位。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p12:e1.  
  Applicability: `{"engine":null,"make":"Honda","model":"本田车系"}`  
- **principle_simple_first**: 诊断原则（2）先简后繁：直观检查最为简单，可先用看、摸、听等就车检查项目进行检查——看线路是否松脱断裂、油路是否漏油、进气管路有无破损漏气；摸可疑线路连接处有无不正常高温以判断接触不良；听有无漏气声、发动机异响及喷油器有无规律的咔嗒声。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p12:e1.  
  Applicability: `{"engine":null,"make":"Honda","model":"本田车系"}`  
- **principle_familiar_first**: 诊断原则（3）为先熟后生：受结构、使用环境等因素影响，一种故障现象往往在某几个总成或部件上最常出现，所以应先查这些常见部位；找不到故障时，再去查其他较少出现的可能部位。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p12:e1.  
  Applicability: `{"engine":null,"make":"Honda","model":"本田车系"}`  
- **principle_code_first**: 诊断原则（4）为代码优先：电控系统通常带有故障自诊断功能，因此应先读故障码，并对故障码指向的部位进行检查和排除；该部位的故障排除之后若故障现象依然存在，再检查其他可能有故障的部位。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p12:e1.  
  Applicability: `{"engine":null,"make":"Honda","model":"本田车系"}`  
- **principle_think_before_act**: 诊断原则（5）是先思后行：面对发动机的故障表现，应当先分析故障、弄清可能的原因有哪些，然后再动手检查。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p12:e1.  
  Applicability: `{"engine":null,"make":"Honda","model":"本田车系"}`  
- **principle_prepare_before_use**: 诊断原则（6）为先备后用：检修这一车型之前，要备好相关的检修数据资料和检测工具；还可以找一辆没有故障的同类车，测出其系统相关参数，作为检查同类车辆时的对比依据。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p12:e1.  
  Applicability: `{"engine":null,"make":"Honda","model":"本田车系"}`  
- **method_visual_diagnosis**: 诊断方法（1）为直观诊断，即靠人的感官去观察、倾听和嗅闻故障表现，在掌握其特点后进行分析判断，对故障所在的范围和部位作出初步估计。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p12:e2.  
  Applicability: `{"engine":null,"make":"Honda","model":"本田车系"}`  
- **method_self_diagnosis_system**: 诊断方法（2）是借助自诊断系统：随车诊断依靠汽车电控装置的故障自诊断功能来查找电控发动机的故障，做法是先读出发动机电控系统的故障码，再依照故障码表给出的提示迅速定位故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p12:e2.  
  Applicability: `{"engine":null,"make":"Honda","model":"本田车系"}`  
- **method_simple_instruments**: 诊断方法（3）利用简单仪表诊断：如利用万用表对电控发动机故障进行诊断。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p12:e2.  
  Applicability: `{"engine":null,"make":"Honda","model":"本田车系"}`  
- **method_dtc_diagnosis**: 诊断方法（4）故障码诊断法：使用故障诊断仪读取故障码、读取数据流进行检测分析并找出故障原因的一种方法。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p12:e2.  
  Applicability: `{"engine":null,"make":"Honda","model":"本田车系"}`  
- **method_symptom_simulation**: 诊断方法（5）故障征兆模拟试验方法：主要有振动法、加热法、水淋法和电器全接通法四种。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p12:e2.  
  Applicability: `{"engine":null,"make":"Honda","model":"本田车系"}`  
- **method_part_swapping**: 诊断方法（6）叫部件互换法：拿一个正常的电子部件去替换被怀疑有问题的电子部件，据此判断故障出自哪里。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p12:e2.  
  Applicability: `{"engine":null,"make":"Honda","model":"本田车系"}`  
- **depicted_as_flowchart**: 书中给出汽车故障诊断基本流程（图1-13），该流程以本田HDS诊断仪连接、读取与清除DTC为主线展开。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p12:e3.  
  Applicability: `{"engine":null,"make":"Honda","model":"本田车系"}`  
- **flow_step_intake_and_analysis**: 流程图1-13第一步：询问车主与故障相关的详细信息，包括发生故障的频率、路况、操作情况等；第二步：根据车主的描述进行故障分析。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p13:e1.  
  Applicability: `{"engine":null,"make":"Honda","model":"本田车系"}`  
- **flow_step_connect_hds**: 流程图1-13第三步：将HDS诊断仪连接到诊断插座；如果没有通信，检查检测仪及连接情况。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p13:e1.  
  Applicability: `{"engine":null,"make":"Honda","model":"本田车系"}`  
- **flow_step_read_and_clear_dtc**: 流程图1-13第四、五步：读取DTC（故障码）并将其记录，然后清除DTC。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p13:e1.  
  Applicability: `{"engine":null,"make":"Honda","model":"本田车系"}`  
- **flow_step_confirm_symptom**: 流程图1-13第六步：检查并确认故障症状；若未确认故障，则进行故障症状模拟后回到重新读取DTC。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p13:e1.  
  Applicability: `{"engine":null,"make":"Honda","model":"本田车系"}`  
- **flow_branch_by_dtc_result**: 流程图1-13在重新读取DTC后按结果分支：有故障码时参照具体车型的故障码诊断步骤进行排除；无故障码时执行基本检查，并参考故障症状诊断表。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p13:e1.  
  Applicability: `{"engine":null,"make":"Honda","model":"本田车系"}`  
- **flow_step_locate_circuit_or_part**: 流程图1-13随后：找出故障的电路或元件并执行检查；为确认故障部位，需检查间歇性故障。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p13:e1.  
  Applicability: `{"engine":null,"make":"Honda","model":"本田车系"}`  
- **flow_final_repair_and_recheck**: 流程图1-13收尾步骤：确认故障部位后更换或修理，进行路试并确认故障排除，最后重新连接HDS诊断仪读取故障码并清除。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p13:e1.  
  Applicability: `{"engine":null,"make":"Honda","model":"本田车系"}`  
- **chapter_structure_from_toc**: 据全书目录页，第一章新款本田车系概述含四节：第一节新款本田车系新技术、第二节新款本田车系故障诊断方法、第三节本田专用故障诊断仪、第四节本田故障码表，分别始于印刷页1、8、21、27。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p4:e1.  
  Applicability: `{"engine":null,"make":"Honda","model":"本田车系"}`  
- **name_equivalence_across_text_and_figure**: 正文所述的“VTC油压控制阀”与图1-3中标注的“VTC油控制电磁阀”应为同一部件，仅名称写法不同（模型推断，基于两处描述的功能与位置一致）。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p6:e2.  
  Applicability: `{"engine":null,"make":"Honda","model":"本田车系"}`  
- **term_equivalence_across_text_and_figure**: 图1-8图例中的“窜缸水蒸气”与正文所述“窜气混合气”指同一介质（曲轴箱窜气），用词不同（模型推断，基于同一图与同一 PCV 流向语境）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p10:e1.  
  Applicability: `{"engine":null,"make":"Honda","model":"本田车系"}`  
- **tool_identity_with_honda_scanner**: 图1-13流程中使用的“HDS诊断仪”即本田专用故障诊断仪（HDS为Honda Diagnostic System的通行缩写），对应本书第一章第三节“本田专用故障诊断仪”的主题（模型推断，本书在本批范围内未给出HDS全称）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p13:e1.  
  Applicability: `{"engine":null,"make":"Honda","model":"本田车系"}`  
- **has_step**: 第一步：启动 HDS，软件界面上会显示当前软件的版本（图 1-15）。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p26:e1.  
- **shown_in_figure**: 图 1-15 是 HDS 的启动画面，画面底部显示的版本号为 3.002.032.CHS.WIN32（按图内显示的文字登记）。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p26:e2.  
- **has_step**: 第二步：单击软件界面的按钮启动在线帮助，按下后开始汽车诊断初始化（图 1-16）；按这个按钮之前，诊断仪应当在点火开关打开的状态下与车辆相连；新的车辆操作会显示“输入车辆详细资料”界面。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p26:e1.  
- **has_step**: 第三步的 ①：在车辆详细资料界面（图 1-17）输入完整的 VIN，或者选一个以前用过的 VIN；做完后要填好型号和年份，并把光标移到里程表条目区——诊断仪没有键盘时，可以用下方的按钮区（那里能查到怎样输入 VIN 和里程表的详细信息）。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p26:e1.  
- **has_step**: 第三步的 ②：输入车辆的里程表读数。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p26:e1.  
- **has_step**: 第三步的 ③：如果驱动器输入下拉框可见，就选它并挑出驱动位置（右座驾驶型或左座驾驶型）。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p26:e1.  
- **has_step**: 第三步的 ④：若能从 VIN 判定车辆的型号和年份，界面会把它们直接显示出来。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p26:e1.  
- **has_step**: 第三步的 ⑤：型号和年份判定不出来时，下拉选择框里会列出型号和年份列表，这时要逐个打开每个下拉框，从中挑出正确的型号和年份。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p26:e1.  
- **has_step**: 第三步的 ⑥：所有选项都选好后，界面右下角会出现回车按钮，按它就进入诊断系统的下一部分。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p26:e1.  
- **has_step**: 第四步：选择模式（图 1-18）；做故障诊断时选 HONDA 就可以了。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p26:e1.  
- **has_step**: 第五步：系统选择菜单（图 1-19）用一排按钮列出可选的车辆系统（例如 PGM-FI、AT 等），选择合适的诊断系统：用鼠标双击所需按钮，或者单击按钮再按界面右下角的回车按钮；之后诊断系统会把模式菜单界面突出显示出来。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p27:e1.  
- **has_warning**: 切换到另一个车辆系统时可能弹出一个窗口，提示诊断仪正在与车辆通信、不能执行该功能；按下窗口里的回车按钮，系统会自动切换到正在与车辆通信的那个应用程序，最后要把这个应用程序终止，对其他车辆系统的选择才可用。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p27:e1.  
- **has_step**: 第六步：PGM-FI 工具选择（图 1-20）显示可用于 PGM-FI 车辆系统的功能和工具菜单；用鼠标双击文本，或者单击文本后按界面右下角的回车按钮来选择；选中的条目会高亮显示。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p27:e1.  
- **has_condition**: 功能和工具列表的内容，取决于诊断系统能否识别从 PGM-FI 模块读到的 ECM/PCM 标识符；标识符不在诊断系统的数据库里时，并非所有功能和工具都能使用，此时会出现一条警告消息。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p27:e1.  
- **has_warning**: 选择 ECM/PCM 重新设置功能后，同样可能弹出“通信中不能执行”的窗口：按回车后系统切换到正在通信的应用程序，必须先终止它，ECM/PCM 重新设置功能才能被选择和运行。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p27:e1.  
- **has_function**: DTC 工具每隔几秒就从所选的车辆系统读取 DTC，并把它显示在 DTC 显示屏的左侧界面（图 1-21）。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p27:e2.  
- **has_variation**: 如果车辆系统同时支持永久 DTC 和临时 DTC，显示屏会水平分成上下两层，上面放永久 DTC，下面放临时 DTC；默认格式是只显示永久 DTC 的单层界面。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p27:e2.  
- **has_feature**: DTC 编号按设置详细资料界面（F12 标签）里选定的 HONDA 或 SAE 格式显示，同时显示 DTC 的简要描述、表示存在故障排除功能的状态图标，以及表示该 DTC 带有定格帧的图标。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p27:e2.  
- **has_feature**: 选中一个 DTC，界面右侧会列出它的全部相关帮助；DTC 带有相关的故障排除功能时，故障排除按钮才可用；所有 DTC 显示界面都带滚动条。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p27:e2.  
- **has_limitation**: 当工具是从独立模式启动的时候，就无法与车辆进行实时通信。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p27:e2.  
- **has_feature**: 数据表工具（图 1-22）的全表显示列出所选车辆系统（ECM/PCM）保存的全部可用信号：左侧界面给出每个信号的描述、数值和测量单位。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p27:e3.  
- **has_feature**: 选择右侧的初始值按钮可以查看信号的极限值；任何一个信号超出当前极限值，它所在的行会以黄色高亮显示。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p27:e3.  
- **has_feature**: 选中某个信号行后，右侧界面显示该信号的全部相关帮助，该行变为蓝色高亮；显示的数值随 ECM/PCM 给出的当前值不断刷新。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p27:e3, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p28:e1.  
- **has_feature**: 数值所用 的测量单位可以在设置单位换算界面（F12 标签）里更改；数据表显示界面也都带滚动条。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p28:e1.  
- **has_type**: 快摄设置界面（图 1-23）里的快摄触发显示用来方便地设定快摄在什么时候产生触发点；触发方法有 3 种。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p28:e1.  
- **has_type**: 触发方法之一是手动：由用户选择触发按钮来激活触发点。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p28:e1.  
- **has_type**: 触发方法之二是参数：参数超出了定义的规则，触发点就被激活；可以给两个参数设定触发，在两个条件同时满足或只满足其中一个时触发；产生 DTC 或暂存 DTC 时也会激活触发点。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p28:e1.  
- **has_option**: 触发方法之三是记录时间：用列表框选择把一段信号数据记入快摄数据文件的时长，当前可选值有 30s（默认）、60s、2min、3min。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p28:e1.  
- **has_use**: 触发点滚动条用来设定触发点之前和之后各记录多少数据：例如记录时间定为 30s 时，可以设成触发点前记 10s、触发点后记 20s，合起来正好 30s；设定好触发设置后要选择确认按钮，数据全部记录完毕，快摄工具会自动把它们写进数据文件。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p28:e1.  
- **has_function**: ECM/PCM 重新设置界面（图 1-24）的功能是重新设置当前所选车辆系统的 ECM/PCM；具体效果因 ECM/PCM 而异，通常是清除 DTC、定格帧数据和学习值。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p28:e2.  
- **has_step**: 使用该功能时按界面上的指示操作，用“确认”或“取消”按钮回答全部问题，再按回车进入操作顺序的下一步；功能完成后诊断系统回到“工具选择”菜单。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p28:e2, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p29:e1.  
- **has_step**: 读取故障的第 1 步：起动发动机并检查 MIL（故障指示灯）。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p29:e2.  
- **has_step**: 第 2 步：MIL 如果持续亮着，就把 HDS 接到驾驶人侧仪表板下方的数据传输插头（DLC）上（图 1-25）。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p29:e2.  
- **has_step**: 第 3 步：把点火开关转到 ON（II）位置。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p29:e2.  
- **has_step**: 第 4 步（图 1-26）：开始读取故障信息，主要是检查并记下故障码（DTC）；同时查看冻结故障数据/仪表快摄数据，把所有测到的数据下载下来；然后对照故障码表执行相应的故障处理程序。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p29:e2.  
- **has_reference**: 说明：冻结故障数据反映的是第一次测出故障（缺火，或者燃油微调出了故障）那一刻发动机的工况。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p29:e3.  
- **has_reference**: HDS 可以读出 DTC、冻结故障数据、当前数据以及其他发动机控制模块（ECM）/动力系统控制模块（PCM）数据。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p29:e3.  
- **has_step**: 第 5 步：如果没有测到 DTC，就做相应的 MIL 故障处理。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p29:e3.  
- **shown_in_figure**: 图 1-25 是把 HDS 接到 DLC 上的照片，图 1-26 是开始读取故障信息时操作笔记本电脑的照片。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p29:e4.  
- **has_reference**: 即使断开电源（例如断开蓄电池负极或 19 号 FI 主熔丝（15A）），ECM/PCM 也能保存各类用于系统校正的具体数据；更换了部件之后，应当用 HDS 的“清除指令”把基于故障零部件存储的数据清掉。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p29:e5.  
- **has_type**: HDS 有三种清除指令：DTC 清除指令、ECM/PCM 重新设置、曲轴模式数据清除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p29:e5.  
- **has_function**: DTC 清除指令清除所存储的全部故障码、冻结故障数据和仪表快摄数据；故障处理过程中 DTC 若再次出现，必须通过 HDS 来清除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p29:e5, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p30:e1.  
- **has_function**: ECM/PCM 重新设置指令清除全部故障码、冻结故障数据、仪表快摄数据，以及除曲轴模式数据之外所有用于系统校正的具体数据；ECM/PCM 中的曲轴模式数据被清除后，必须起动曲轴模式学习程序。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p30:e1.  
- **has_function**: 曲轴模式清除指令只能清除曲轴模式数据，主要用于点火不良故障或曲轴传感器故障的检修。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p30:e1.  
- **has_warning**: 一般扫描工具对 ECM/PCM 只提供一种清除设置，一执行就全部清掉——怠速学习、冻结故障数据、仪表快摄数据、曲轴模式学习，还有 DTC，一个不留；清完以后要按先后次序把 ECM/PCM 的怠速学习程序和曲轴模式学习程序各做一遍。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p30:e1.  
- **has_step**: 用 HDS 清除 DTC 的步骤：发动机停止运行时通过 HDS 清除 DTC；关闭点火开关；把点火开关转到 ON（II）并等待 30s；关闭点火开关，断开 DLC 与 HDS 的连接。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p30:e2.  
- **has_step**: 用 HDS 重新设置 ECM/PCM 的步骤：发动机停止运转时通过 HDS 重新设置；关闭点火开关；转到 ON（II）等待 30s；关闭点火开关并断开 DLC 与 HDS 的连接；然后进行 ECM/PCM 怠速学习程序。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p30:e2.  
- **has_step**: 用 HDS 清除曲轴模式/曲轴模式学习程序的步骤：把 HDS 接到驾驶人侧仪表板下方的 DLC 上；点火开关转到 ON（II）；确认 HDS 与 ECM/PCM 之间通信正常（不正常就进入 DLC 电路故障处理程序）；在调节菜单（Adjust Menu）里选择曲轴模式（Crank Pattern）；选择曲轴模式清除（Crank Pattern Clear）并按界面提示执行；CKP 模式学习程序完成。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p30:e2.  
- **has_step**: 不使用 HDS 的学习程序 ①：起动发动机，让它在空载（驻车或空档）下保持 3000r/min 运转，直到散热器风扇开始转动。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p30:e2.  
- **has_step**: ②：在平整道路上试车——自动变速器挂在“2”位或手动变速器挂在 1 档时，让发动机转速从 2500r/min 减到 1000r/min（节气门完全关闭）；③ 把第②步重复若干次。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p30:e2.  
- **has_step**: ④ 关闭点火开关；⑤ 把点火开关转到 ON（II）等待 30s，曲轴模式学习程序即完成。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p30:e2.  
- **has_step**: 终止故障处理程序（必须在故障处理完成之后）：通过 HDS 重新设置 ECM/PCM；进行 ECM/PCM 怠速学习程序；关闭点火开关；断开 DLC 与 HDS 的连接。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p30:e3, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p31:e1.  
- **has_warning**: ECM/PCM 是防起动系统的一个组成部分；更换 ECM/PCM 时防起动装置代码会改变，要让发动机能够起动，必须用 HDS（防起动系统部分）改写防起动装置代码。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p31:e1.  
- **has_reference**: 表 1-2 列出的是本田发动机部分的故障诊断码（PGM-FI 系统），表中每行给出 DTC、检测项目和 MIL 状态。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p31:e2.  
- **has_dtc**: 表 1-2 中故障码 P0102 对应的检测项目是「空气质量流量（MAF）传感器电路电压低」，MIL 状态为点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p31:e2.  
- **has_dtc**: 表 1-2 中故障码 P0103 对应的检测项目是「空气质量流量（MAF）传感器电路电压高」，MIL 状态为点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p31:e2.  
- **has_dtc**: 表 1-2 中故障码 P0107 对应的检测项目是「进气歧管绝对压力（MAP）传感器电路电压低」，MIL 状态为点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p31:e2.  
- **has_dtc**: 表 1-2 中故障码 P0108 对应的检测项目是「进气歧管绝对压力（MAP）传感器电路电压高」，MIL 状态为点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p31:e2.  
- **has_dtc**: 表 1-2 中故障码 P0112 对应的检测项目是「进气温度（IAT）传感器电路电压低」，MIL 状态为点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p31:e2.  
- **has_dtc**: 表 1-2 中故障码 P0113 对应的检测项目是「进气温度（IAT）传感器电路电压高」，MIL 状态为点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p31:e2.  
- **has_dtc**: 表 1-2 中故障码 P0117 对应的检测项目是「发动机冷却液温度（ECT）传感器 1 电路电压低」，MIL 状态为点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p31:e2.  
- **has_dtc**: 表 1-2 中故障码 P0118 对应的检测项目是「发动机冷却液温度（ECT）传感器 1 电路电压高」，MIL 状态为点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p31:e2.  
- **has_dtc**: 表 1-2 中故障码 P0122 对应的检测项目是「节气门位置（TP）传感器 A 电路电压低」，MIL 状态为点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p31:e2.  
- **has_dtc**: 表 1-2 中故障码 P0123 对应的检测项目是「节气门位置（TP）传感器 A 电路电压高」，MIL 状态为点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p31:e2.  
- **has_dtc**: 表 1-2 中故障码 P0133 对应的检测项目是「空燃比（A/F）传感器（S1）响应故障/反应迟缓」，MIL 状态为点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p31:e2.  
- **has_dtc**: 表 1-2 中故障码 P0134 对应的检测项目是「空燃比（A/F）传感器（S1）加热器系统故障」，MIL 状态为点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p31:e2.  
- **has_dtc**: 表 1-2 中故障码 P0135 对应的检测项目是「空燃比（A/F）传感器（S1）加热器电路故障」，MIL 状态为点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p31:e2.  
- **has_dtc**: 表 1-2 中故障码 P0137 对应的检测项目是「副热氧传感器（副 HO2S（S2））电路低电压」，MIL 状态为点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p31:e2.  
- **has_dtc**: 表 1-2 中故障码 P0138 对应的检测项目是「副热氧传感器（副 HO2S（S2））电路高电压」，MIL 状态为点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p31:e2.  
- **has_dtc**: 表 1-2 中故障码 P0139 对应的检测项目是「副热氧传感器（副 HO2S（S2））响应慢」，MIL 状态为点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p31:e2.  
- **has_dtc**: 表 1-2 中故障码 P0141 对应的检测项目是「副热氧传感器（副 HO2S（S2））加热器电路故障」，MIL 状态为点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p31:e2.  
- **has_dtc**: 表 1-2 中故障码 P0171 对应的检测项目是「燃油系统混合气过稀」，MIL 状态为点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p31:e2.  
- **has_dtc**: 表 1-2 中故障码 P0172 对应的检测项目是「燃油系统混合气过浓」，MIL 状态为点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p31:e2.  
- **has_dtc**: 表 1-2 中故障码 P0222 对应的检测项目是「节气门位置（TP）传感器 B 电路电压低」，MIL 状态为点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p31:e2.  
- **has_dtc**: 表 1-2 中故障码 P0223 对应的检测项目是「节气门位置（TP）传感器 B 电路电压高」，MIL 状态为点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p31:e2.  
- **has_dtc**: 表 1-2 的最后一行：P0300 附带下列任何代码（P0301、P0302、P0303、P0304）时，检测项目为「检测到随机缺火」，MIL 点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p31:e2.  
- **has_title**: 表1-1 的表题是“发动机系统常见故障与诊断方法”。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p14:e2.  
- **has_column**: 表1-1 左栏的栏名为“故障现象”。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p14:e2.  
- **has_column**: 表1-1 右栏的栏名为“故障原因和主要部件”。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p14:e2.  
- **listed_in_section**: 表1-1 放在名为“四、常见故障的诊断”的一节之下，由一句引导语引出。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p14:e1.  
- **describes_layout**: 表1-1 中，各噪声行、过热与油液类的各行，以及“发动机转不动”、印刷页 18 的“发动机爆燃”、“怠速转速太高”“怠速转速太低”各行，都是左栏写现象、右栏直接列原因，不按系统分组。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p14:e3, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p15:e3, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p16:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p16:e3, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p19:e2, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p22:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p22:e2, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p22:e3.  
- **describes_layout**: 表1-1 中，从“发动机不能起动或起动困难”这一行起的大多数行，在右栏的位置分成两列：靠左的一列写系统分组名（如点火系统、燃油系统），靠右的一列写具体条目；个别条目横跨右栏，不归属任何分组。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p16:e4, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p17:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p17:e2, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p18:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p18:e2, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p18:e3, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p19:e3, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e2, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e3, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p21:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p21:e2, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p22:e4, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p23:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p23:e2.  
- **describes_structure**: 表1-1 从印刷页 11 到印刷页 19 的每个续页都重复两栏的栏名，并在表头上方右侧标注“（续）”。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p15:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p16:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p17:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p18:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p19:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p21:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p22:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p23:e1.  
- **spans_printed_pages**: 表1-1 从印刷页 10 开始，到印刷页 19 的上部结束，对应 pdf 第 14–23 页。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p14:e2, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p23:e2.  
- **has_sound_characteristic**: 表1-1的说明是：主轴承磨损或损坏之后发出的这种噪声，音色通常偏沉闷。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p14:e3.  
- **loudest_when**: 发动机带着高负荷运转或是急加速时，这种噪声响得最厉害。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p14:e3.  
- **may_indicate**: 表1-1的说明文字把这种噪声说成是主轴承磨损或损坏之后产生的；该项不在该行下面的编号原因清单之内。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p14:e3.  
- **presents_as**: 曲轴端隙过大时，表现是断断续续的敲击声，或者是比主轴承磨损所发出的更尖锐的敲击声。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p14:e3.  
- **may_indicate**: 表1-1把「机油泵压力过低」列为「主轴承噪声」的主要原因之一（第 1 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p14:e3.  
- **may_indicate**: 表1-1把「机油太稀，或机油及机油滤清器太脏」列为「主轴承噪声」的主要原因之一（第 2 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p14:e3.  
- **may_indicate**: 表1-1把「主轴承间隙太大」列为「主轴承噪声」的主要原因之一（第 3 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p14:e3.  
- **may_indicate**: 表1-1把「曲轴端隙太大」列为「主轴承噪声」的主要原因之一（第 4 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p14:e3.  
- **may_indicate**: 表1-1把「曲轴轴颈失圆（圆度超差）」列为「主轴承噪声」的主要原因之一（第 5 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p14:e3.  
- **may_indicate**: 表1-1把「飞轮或变矩器太松」列为「主轴承噪声」的主要原因之一（第 6 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p14:e3.  
- **may_indicate**: 表1-1把「主轴承盖太松」列为「主轴承噪声」的主要原因之一（第 7 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p14:e3.  
- **may_indicate**: 表1-1把「曲轴安装不当」列为「主轴承噪声」的主要原因之一（第 8 项）。该项原文以“等”字收尾，所列不止于此。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p14:e3.  
- **describes_condition**: 按表1-1的描述，连杆轴承一旦损坏或磨损，发动机不论以什么转速运转都会发出敲击声。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p14:e4.  
- **may_indicate**: 表1-1的说明文字把这种敲击声说成是连杆轴承损坏或磨损之后产生的；该项不在该行下面的编号原因清单之内。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p14:e4.  
- **confusable_with**: 磨损还处在早期阶段时，连杆发出的噪声很难同活塞敲缸区分开。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p14:e4.  
- **confusable_with**: 磨损还处在早期阶段时，连杆发出的噪声很难同活塞销松旷（此处原文作“太松”）的情况区分开。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p14:e4.  
- **varies_with_rpm**: 发动机转速提高时，连杆的敲击声也随之“升高”（原文用词）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p14:e4.  
- **loudest_when**: 这种噪声在发动机减速的时候最大。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p14:e4.  
- **may_indicate**: 表1-1把「轴承间隙太大」列为「连杆轴承响」的主要原因之一（第 1 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p14:e4.  
- **may_indicate**: 表1-1把「轴承连杆轴颈磨损」列为「连杆轴承响」的主要原因之一（第 2 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p14:e4.  
- **may_indicate**: 表1-1把「机油太稀，或机油及机油滤清器太脏」列为「连杆轴承响」的主要原因之一（第 3 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p14:e4.  
- **may_indicate**: 表1-1把「机油压力太低」列为「连杆轴承响」的主要原因之一（第 4 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p14:e4.  
- **may_indicate**: 表1-1把「曲轴轴颈失圆（圆度超差）」列为「连杆轴承响」的主要原因之一（第 5 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p14:e4.  
- **may_indicate**: 表1-1把「连杆错位」列为「连杆轴承响」的主要原因之一（第 6 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p14:e4.  
- **may_indicate**: 表1-1把「连杆螺母未按规定力矩拧紧」列为「连杆轴承响」的主要原因之一（第 7 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p14:e4.  
- **may_indicate**: 表1-1把「轴瓦不对或轴瓦错位」列为「连杆轴承响」的主要原因之一（第 8 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p14:e4.  
- **has_sound_characteristic**: 书中对这种噪声的描述是：出现的频率高，而敲击声偏低。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p14:e5.  
- **describes_condition**: 不论发动机是怠速、以高转速运转还是承受高负荷，这种噪声的强度一般都保持不变。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p14:e5.  
- **may_indicate**: 表1-1把「正时链条磨损」列为「正时链条和链轮噪声」的主要原因之一（第 1 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p14:e5.  
- **may_indicate**: 表1-1把「链轮损坏」列为「正时链条和链轮噪声」的主要原因之一（第 2 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p14:e5.  
- **may_indicate**: 表1-1把「凸轮轴或曲轴上的链轮太松」列为「正时链条和链轮噪声」的主要原因之一（第 3 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p14:e5.  
- **may_indicate**: 表1-1把「凸轮轴或曲轴端隙太大」列为「正时链条和链轮噪声」的主要原因之一（第 4 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p14:e5.  
- **confusable_with**: 表中把活塞销、活塞、连杆三者的噪声合在一起说“很难区分”；本条指活塞噪声与活塞销噪声难以分辨。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p14:e6.  
- **confusable_with**: 表中把活塞销、活塞、连杆三者的噪声合在一起说“很难区分”；本条指活塞噪声与连杆噪声难以分辨。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p14:e6.  
- **confusable_with**: 表中把活塞销、活塞、连杆三者的噪声合在一起说“很难区分”；本条指活塞销噪声与连杆噪声难以分辨。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p14:e6.  
- **presents_as**: 活塞销松旷时，会发出比较尖锐的、成双的敲击声。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p14:e6.  
- **presents_as**: 活塞销若装配不当，通常在发动机怠速时能听到轻微的嘀嗒声；在怠速下突然加速、随后又减速的时候也能听到。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p14:e6.  
- **audibility_condition**: 发动机不带负荷时，上面说的轻微嘀嗒声听得更清楚。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p14:e6.  
- **presents_as**: 活塞与缸孔之间的间隙过大时，活塞会发出敲击声。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p14:e6.  
- **has_sound_characteristic**: 这种敲击声听上去像金属撞击，就好比活塞在行程当中敲打缸壁。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p14:e6.  
- **varies_with_warmup**: 随着发动机预热，活塞的敲击声会减弱。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p14:e6.  
- **describes_condition**: 书中给出的解释是：发动机冷态时活塞与缸孔之间的间隙偏大，所以冷车时敲缸声更大。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p14:e6.  
- **describes_condition**: 如果间隙只是轻微变差，发动机热车之后活塞与缸孔之间的间隙会变小，这时敲击声就不明显了。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p14:e6.  
- **may_indicate**: 表1-1把「活塞销磨损或太松」列为「活塞噪声」的主要原因之一（第 1 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p15:e1.  
- **may_indicate**: 表1-1把「活塞销装配不当」列为「活塞噪声」的主要原因之一（第 2 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p15:e1.  
- **may_indicate**: 表1-1把「活塞与缸孔的间隙太大」列为「活塞噪声」的主要原因之一（第 3 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p15:e1.  
- **may_indicate**: 表1-1把「润滑不足」列为「活塞噪声」的主要原因之一（第 4 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p15:e1.  
- **may_indicate**: 表1-1把「活塞顶部积炭撞击气缸盖」列为「活塞噪声」的主要原因之一（第 5 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p15:e1.  
- **may_indicate**: 表1-1把「活塞环槽磨损或折断」列为「活塞噪声」的主要原因之一（第 6 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p15:e1.  
- **may_indicate**: 表1-1把「活塞断裂」列为「活塞噪声」的主要原因之一（第 7 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p15:e1.  
- **may_indicate**: 表1-1把「连杆错位」列为「活塞噪声」的主要原因之一（第 8 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p15:e1.  
- **may_indicate**: 表1-1把「活塞环磨损或折断」列为「活塞噪声」的主要原因之一（第 9 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p15:e1.  
- **may_indicate**: 表1-1把「活塞槽间隙太大」列为「活塞噪声」的主要原因之一（第 10 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p15:e1.  
- **may_indicate**: 表1-1把「活塞环端隙不足」列为「活塞噪声」的主要原因之一（第 11 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p15:e1.  
- **may_indicate**: 表1-1把「活塞错位180°」列为「活塞噪声」的主要原因之一（第 12 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p15:e1.  
- **may_indicate**: 表1-1把「活塞裙部形状不正确」列为「活塞噪声」的主要原因之一（第 13 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p15:e1.  
- **has_sound_characteristic**: 气门噪声是一种清脆而且有节奏的敲击声。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p15:e2.  
- **varies_with_rpm**: 发动机转速升高时，这种敲击声也随之“增加”（原文用词）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p15:e2.  
- **describes_condition**: 发动机处于冷态时——尤其是停放很久的发动机——气门内部的油压还没有建立，此时出现轻微的敲击声是允许的。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p15:e2.  
- **diagnostic_prerequisite**: 要确定是不是气门噪声，必须先把发动机预热到正常的工作温度。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p15:e2.  
- **diagnosed_by**: 如果发动机气门机构出现了不正常的噪声，可以用听诊器来找出产生故障的气门部件。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p15:e2.  
- **may_indicate**: 表1-1把「气门弹簧折断或弹力不足」列为「气门噪声」的主要原因之一（第 1 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p15:e2.  
- **may_indicate**: 表1-1把「气门粘结或翘曲」列为「气门噪声」的主要原因之一（第 2 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p15:e2.  
- **may_indicate**: 表1-1把「凸轮轴凸圆损坏或加工不良」列为「气门噪声」的主要原因之一（第 3 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p15:e2.  
- **may_indicate**: 表1-1把「气门润滑不良、油压过低」列为「气门噪声」的主要原因之一（第 4 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p15:e2.  
- **may_indicate**: 表1-1把「气门与气门导管之间间隙太大」列为「气门噪声」的主要原因之一（第 5 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p15:e2.  
- **may_indicate**: 表1-1把「气门导管磨损」列为「气门噪声」的主要原因之一（第 6 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p15:e2.  
- **may_indicate**: 表1-1把「气门摇臂磨损」列为「气门噪声」的主要原因之一（第 7 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p15:e2.  
- **may_indicate**: 表1-1把「气门摇臂螺栓折断」列为「气门噪声」的主要原因之一（第 8 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p15:e2.  
- **may_indicate**: 表1-1把「气门摇臂附件太松或磨损」列为「气门噪声」的主要原因之一（第 9 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p15:e2.  
- **may_indicate**: 表1-1把「气门导管磨损或错位」列为「气门噪声」的主要原因之一（第 10 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p15:e2.  
- **may_indicate**: 表1-1把「冷却液不足，或所用冷却液非指定型号、甚至以水代替」列为「发动机过热」的主要原因之一（第 1 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p15:e3.  
- **leads_to**: 书中对上述情形给出的结果是：散热变差，冷却液的沸点下降。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p15:e3.  
- **may_indicate**: 表1-1把「冷却液系统密封不良」列为「发动机过热」的主要原因之一（第 2 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p15:e3.  
- **describes_condition**: 冷却液系统密封不良时，系统压力达不到规定的数值。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p15:e3.  
- **leads_to**: 由此带来的后果是冷却液的沸点下降。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p15:e3.  
- **may_indicate**: 表1-1把「冷却水道堵塞」列为「发动机过热」的主要原因之一（第 3 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p15:e3.  
- **leads_to**: 冷却水道被堵后，冷却液的循环变差。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p15:e3.  
- **may_indicate**: 表1-1把「冷却液水泵有故障或传动带打滑」列为「发动机过热」的主要原因之一（第 4 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p15:e3.  
- **may_indicate**: 表1-1把「节温器不能有效打开」列为「发动机过热」的主要原因之一（第 5 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p15:e3.  
- **leads_to**: 节温器不能有效打开时，冷却液的循环变差。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p15:e3.  
- **may_indicate**: 表1-1把「散热器片被脏物堵塞」列为「发动机过热」的主要原因之一（第 6 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p15:e3.  
- **leads_to**: 散热器片被脏物堵住后，空气难以有效地从散热器表面通过。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p15:e3.  
- **may_indicate**: 表1-1把「冷却风扇故障或其他控制电路故障」列为「发动机过热」的主要原因之一（第 7 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p15:e3.  
- **leads_to**: 其结果是冷却风扇不能正常转动。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p15:e3.  
- **may_indicate**: 表1-1把「散热器盖限压阀损坏」列为「冷却液泄漏」的主要原因之一（第 1 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p16:e1.  
- **leads_to**: 书中称：散热器盖限压阀损坏会造成系统压力过高。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p16:e1.  
- **leads_to**: 或者造成散热器盖失去密封作用。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p16:e1.  
- **may_indicate**: 表1-1把「冷却液回水壶软管泄漏」列为「冷却液泄漏」的主要原因之一（第 2 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p16:e1.  
- **may_indicate**: 表1-1把「冷却系统各软管因老化而泄漏，或管接头松脱、密封不良」列为「冷却液泄漏」的主要原因之一（第 3 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p16:e1.  
- **may_indicate**: 表1-1把「水泵衬垫泄漏或水泵水封失效」列为「冷却液泄漏」的主要原因之一（第 4 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p16:e1.  
- **may_indicate**: 表1-1把「散热器损坏，或缸体与缸盖有裂纹、气缸盖密封垫损坏」列为「冷却液泄漏」的主要原因之一（第 5 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p16:e1.  
- **may_indicate**: 表1-1把「冷却液排放螺栓、排气螺钉、加热器等出现泄漏」列为「冷却液泄漏」的主要原因之一（第 6 项）。该项原文以“等”字收尾，所列不止于此。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p16:e1.  
- **may_indicate**: 表1-1把「未用推荐型号的机油，特别是黏度不适当」列为「机油消耗过多」的主要原因之一（第 1 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p16:e2.  
- **may_indicate**: 表1-1把「持续高速行驶或负荷过大」列为「机油消耗过多」的主要原因之一（第 2 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p16:e2.  
- **may_indicate**: 表1-1把「曲轴箱通风系统失效」列为「机油消耗过多」的主要原因之一（第 3 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p16:e2.  
- **may_indicate**: 表1-1把「机油泄漏」列为「机油消耗过多」的主要原因之一（第 4 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p16:e2.  
- **may_indicate**: 表1-1把「活塞、活塞环过度磨损或安装不当」列为「机油消耗过多」的主要原因之一（第 5 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p16:e2.  
- **may_indicate**: 表1-1把「气门油封失效，或气门杆与导管过度磨损致间隙过大」列为「机油消耗过多」的主要原因之一（第 6 项）。该项原文以“等”字收尾，所列不止于此。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p16:e2.  
- **may_indicate**: 表1-1把「机油不足、液面过低」列为「机油压力过低或无压力」的原因之一（第 1 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p16:e3.  
- **may_indicate**: 表1-1把「机油黏度不对或机油被稀释」列为「机油压力过低或无压力」的原因之一（第 2 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p16:e3.  
- **may_indicate**: 表1-1把「集滤器滤网堵塞」列为「机油压力过低或无压力」的原因之一（第 3 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p16:e3.  
- **may_indicate**: 表1-1把「机油滤清器堵塞」列为「机油压力过低或无压力」的原因之一（第 4 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p16:e3.  
- **may_indicate**: 表1-1把「吸油管有裂纹或孔洞」列为「机油压力过低或无压力」的原因之一（第 5 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p16:e3.  
- **may_indicate**: 表1-1把「机油泵过度磨损或齿轮损坏」列为「机油压力过低或无压力」的原因之一（第 6 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p16:e3.  
- **may_indicate**: 表1-1把「机油道开裂或堵塞」列为「机油压力过低或无压力」的原因之一（第 7 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p16:e3.  
- **may_indicate**: 表1-1把「机油道堵塞」列为「机油压力过低或无压力」的原因之一（第 8 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p16:e3.  
- **may_indicate**: 表1-1把「压力调节阀卡滞」列为「机油压力过低或无压力」的原因之一（第 9 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p16:e3.  
- **may_indicate**: 表1-1把「曲轴主轴承或连杆轴承严重磨损」列为「机油压力过低或无压力」的原因之一（第 10 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p16:e3.  
- **leads_to**: 书中称：曲轴主轴承或连杆轴承严重磨损会造成漏油。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p16:e3.  
- **may_indicate**: 表1-1把「凸轮轴过度磨损或机加工不良」列为「机油压力过低或无压力」的原因之一（第 10 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p16:e3.  
- **has_cause_group**: 表1-1「发动机不能起动或起动困难」行把所列原因按系统归类，其中「防起动控制系统」一组下面有 1 个条目。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p16:e4.  
- **may_indicate**: 表1-1把「防起动控制系统故障」列为「发动机不能起动或起动困难」的可能原因之一（防起动控制系统组，未编号条目）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p16:e4.  
- **has_cause_group**: 表1-1「发动机不能起动或起动困难」行把所列原因按系统归类，其中「点火系统」一组下面有 4 个条目。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p16:e4.  
- **may_indicate**: 表1-1把「点火线圈及其线路故障」列为「发动机不能起动或起动困难」的可能原因之一（点火系统组，第 1 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p16:e4.  
- **may_indicate**: 表1-1把「火花塞不正常」列为「发动机不能起动或起动困难」的可能原因之一（点火系统组，第 2 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p16:e4.  
- **may_indicate**: 表1-1把「CKP（曲轴位置）或 CMP（凸轮轴位置）传感器及其线路故障」列为「发动机不能起动或起动困难」的可能原因之一（点火系统组，第 3 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p16:e4.  
- **may_indicate**: 表1-1把「ECM/PCM 及其相关电路故障」列为「发动机不能起动或起动困难」的可能原因之一（点火系统组，第 4 项）。该项原文以“等”字收尾，所列不止于此。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p16:e4.  
- **has_cause_group**: 表1-1「发动机不能起动或起动困难」行把所列原因按系统归类，其中「燃油系统」一组下面有 8 个条目。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p16:e4.  
- **may_indicate**: 表1-1把「燃油压力异常」列为「发动机不能起动或起动困难」的可能原因之一（燃油系统组，第 1 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p16:e4.  
- **may_indicate**: 表1-1把「燃油泵及燃油泵控制电路故障」列为「发动机不能起动或起动困难」的可能原因之一（燃油系统组，第 2 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p16:e4.  
- **may_indicate**: 表1-1把「喷油器堵塞或损坏」列为「发动机不能起动或起动困难」的可能原因之一（燃油系统组，第 3 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p16:e4.  
- **may_indicate**: 表1-1把「燃油质量差」列为「发动机不能起动或起动困难」的可能原因之一（燃油系统组，第 4 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p16:e4.  
- **may_indicate**: 表1-1把「发动机冷却液温度（ECT）传感器及其线路故障」列为「发动机不能起动或起动困难」的可能原因之一（燃油系统组，第 5 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p16:e4.  
- **may_indicate**: 表1-1把「空气流量（MAP）传感器及其线路故障」列为「发动机不能起动或起动困难」的可能原因之一（燃油系统组，第 6 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p16:e4.  
- **may_indicate**: 表1-1把「怠速控制系统故障」列为「发动机不能起动或起动困难」的可能原因之一（燃油系统组，第 7 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p16:e4.  
- **may_indicate**: 表1-1把「EGR 系统连接、密封或动作不正常」列为「发动机不能起动或起动困难」的可能原因之一（燃油系统组，第 8 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p16:e4.  
- **has_cause_group**: 表1-1「发动机不能起动或起动困难」行把所列原因按系统归类，其中「发动机机械系统」一组下面有 2 个条目。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p16:e4.  
- **may_indicate**: 表1-1把「气缸压力不正常」列为「发动机不能起动或起动困难」的可能原因之一（发动机机械系统组，第 1 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p16:e4.  
- **may_indicate**: 表1-1把「活塞、缸盖、气门组件、凸轮轴或正时的安装不正确」列为「发动机不能起动或起动困难」的可能原因之一（发动机机械系统组，第 2 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p16:e4.  
- **has_cause_group**: 表1-1「动力不稳（功率波动）」行把所列原因按系统归类，其中「点火系统」一组下面有 3 个条目。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p17:e1.  
- **may_indicate**: 表1-1把「点火线圈及其线路故障」列为「动力不稳（功率波动）」的可能原因之一（点火系统组，第 1 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p17:e1.  
- **may_indicate**: 表1-1把「火花塞损坏或型号不对」列为「动力不稳（功率波动）」的可能原因之一（点火系统组，第 2 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p17:e1.  
- **may_indicate**: 表1-1把「点火系统相关控制线路故障」列为「动力不稳（功率波动）」的可能原因之一（点火系统组，第 3 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p17:e1.  
- **has_cause_group**: 表1-1「动力不稳（功率波动）」行把所列原因按系统归类，其中「燃油系统」一组下面有 11 个条目。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p17:e1.  
- **may_indicate**: 表1-1把「燃油质量不过关」列为「动力不稳（功率波动）」的可能原因之一（燃油系统组，第 1 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p17:e1.  
- **may_indicate**: 表1-1把「燃油压力异常」列为「动力不稳（功率波动）」的可能原因之一（燃油系统组，第 2 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p17:e1.  
- **may_indicate**: 表1-1把「燃油泵滤网堵塞」列为「动力不稳（功率波动）」的可能原因之一（燃油系统组，第 3 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p17:e1.  
- **may_indicate**: 表1-1把「喷油器故障或其线路连接不正常」列为「动力不稳（功率波动）」的可能原因之一（燃油系统组，第 4 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p17:e1.  
- **may_indicate**: 表1-1把「燃油泵故障」列为「动力不稳（功率波动）」的可能原因之一（燃油系统组，第 5 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p17:e1.  
- **may_indicate**: 表1-1把「发动机冷却液温度（ECT）传感器及其线路故障」列为「动力不稳（功率波动）」的可能原因之一（燃油系统组，第 6 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p17:e1.  
- **may_indicate**: 表1-1把「MAF（空气质量流量）或 IAT（进气温度）传感器及其线路故障」列为「动力不稳（功率波动）」的可能原因之一（燃油系统组，第 7 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p17:e1.  
- **may_indicate**: 表1-1把「副热氧传感器（副HO2S（S2））与空燃比（A/F）传感器及其线路故障」列为「动力不稳（功率波动）」的可能原因之一（燃油系统组，第 8 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p17:e1.  
- **may_indicate**: 表1-1把「空气滤清器堵塞」列为「动力不稳（功率波动）」的可能原因之一（燃油系统组，第 9 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p17:e1.  
- **may_indicate**: 表1-1把「EGR 系统及其线路故障」列为「动力不稳（功率波动）」的可能原因之一（燃油系统组，第 10 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p17:e1.  
- **may_indicate**: 表1-1把「ECM/PCM 及其相关电路故障」列为「动力不稳（功率波动）」的可能原因之一（燃油系统组，第 11 项）。该项原文以“等”字收尾，所列不止于此。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p17:e1.  
- **may_indicate**: 表1-1把「排气管、消声器或三元催化转化器发生堵塞或损坏」列为「动力不稳（功率波动）」的可能原因之一（未编号，也不归属任何系统分组）。该项原文以“等”字收尾，所列不止于此。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p17:e1.  
- **may_indicate**: 表1-1把「变速器、变矩器故障」列为「动力不稳（功率波动）」的可能原因之一（未编号，也不归属任何系统分组）。该项原文以“等”字收尾，所列不止于此。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p17:e1.  
- **has_cause_group**: 表1-1「功率不足，加速不良」行把所列原因按系统归类，其中「点火系统」一组下面有 5 个条目。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p17:e2.  
- **may_indicate**: 表1-1把「点火线圈及其线路故障」列为「功率不足，加速不良」的可能原因之一（点火系统组，第 1 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p17:e2.  
- **may_indicate**: 表1-1把「火花塞损坏或型号不对」列为「功率不足，加速不良」的可能原因之一（点火系统组，第 2 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p17:e2.  
- **may_indicate**: 表1-1把「CKP（曲轴位置）或 CMP（凸轮轴位置）传感器及其线路故障」列为「功率不足，加速不良」的可能原因之一（点火系统组，第 3 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p17:e2.  
- **may_indicate**: 表1-1把「点火正时不对」列为「功率不足，加速不良」的可能原因之一（点火系统组，第 4 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p17:e2.  
- **may_indicate**: 表1-1把「ECM/PCM 及其相关电路故障」列为「功率不足，加速不良」的可能原因之一（点火系统组，第 5 项）。该项原文以“等”字收尾，所列不止于此。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p17:e2.  
- **has_cause_group**: 表1-1「功率不足，加速不良」行把所列原因按系统归类，其中「燃油系统」一组下面有 8 个条目。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p17:e2.  
- **may_indicate**: 表1-1把「燃油压力异常」列为「功率不足，加速不良」的可能原因之一（燃油系统组，第 1 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p17:e2.  
- **may_indicate**: 表1-1把「喷油器堵塞、发卡或损坏」列为「功率不足，加速不良」的可能原因之一（燃油系统组，第 2 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p17:e2.  
- **may_indicate**: 表1-1把「燃油油品不良，含过多杂质、水分或酒精」列为「功率不足，加速不良」的可能原因之一（燃油系统组，第 3 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p17:e2.  
- **may_indicate**: 表1-1把「节气门体过脏或损坏」列为「功率不足，加速不良」的可能原因之一（燃油系统组，第 4 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p17:e2.  
- **may_indicate**: 表1-1把「MAF（空气质量流量）或 IAT（进气温度）传感器及其线路故障」列为「功率不足，加速不良」的可能原因之一（燃油系统组，第 5 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p17:e2.  
- **may_indicate**: 表1-1把「EGR 阀系统故障」列为「功率不足，加速不良」的可能原因之一（燃油系统组，第 6 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p17:e2.  
- **may_indicate**: 表1-1把「副热氧传感器（副HO2S（S2））与空燃比（A/F）传感器及其线路故障」列为「功率不足，加速不良」的可能原因之一（燃油系统组，第 7 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p17:e2.  
- **may_indicate**: 表1-1把「爆燃传感器及其线路故障」列为「功率不足，加速不良」的可能原因之一（燃油系统组，第 8 项）。该项原文以“等”字收尾，所列不止于此。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p17:e2.  
- **has_cause_group**: 表1-1「功率不足，加速不良」行把所列原因按系统归类，其中「发动机机械系统」一组下面有 4 个条目。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p17:e2.  
- **may_indicate**: 表1-1把「气缸压力不正常」列为「功率不足，加速不良」的可能原因之一（发动机机械系统组，第 1 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p17:e2.  
- **may_indicate**: 表1-1把「活塞与缸孔磨损过度」列为「功率不足，加速不良」的可能原因之一（发动机机械系统组，第 2 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p17:e2.  
- **may_indicate**: 表1-1把「进、排门密封不良」列为「功率不足，加速不良」的可能原因之一（发动机机械系统组，第 3 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p17:e2.  
- **may_indicate**: 表1-1把「排气管、三元催化转化器堵塞」列为「功率不足，加速不良」的可能原因之一（发动机机械系统组，第 4 项）。该项原文以“等”字收尾，所列不止于此。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p17:e2.  
- **may_indicate**: 表1-1把「变矩器及变速器内部不正常」列为「功率不足，加速不良」的可能原因之一（未编号，也不归属任何系统分组）。该项原文以“等”字收尾，所列不止于此。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p17:e2.  
- **has_cause_group**: 表1-1「发动机爆燃」行把所列原因按系统归类，其中「燃油系统」一组下面有 7 个条目。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p18:e1.  
- **may_indicate**: 表1-1把「燃油压力异常」列为「发动机爆燃」的可能原因之一（燃油系统组，第 1 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p18:e1.  
- **may_indicate**: 表1-1把「燃油调整过稀」列为「发动机爆燃」的可能原因之一（燃油系统组，第 2 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p18:e1.  
- **may_indicate**: 表1-1把「燃油油品不良，含过多杂质、水分或酒精」列为「发动机爆燃」的可能原因之一（燃油系统组，第 3 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p18:e1.  
- **may_indicate**: 表1-1把「点火正时不对」列为「发动机爆燃」的可能原因之一（燃油系统组，第 4 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p18:e1.  
- **may_indicate**: 表1-1把「爆燃传感器及其线路故障」列为「发动机爆燃」的可能原因之一（燃油系统组，第 5 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p18:e1.  
- **may_indicate**: 表1-1把「发动机冷却液温度（ECT）传感器及其线路故障」列为「发动机爆燃」的可能原因之一（燃油系统组，第 6 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p18:e1.  
- **may_indicate**: 同一项接着指出：发动机冷却液温度过高会引起发动机爆燃（原文用“会造成”，此处按可能原因登记）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p18:e1.  
- **diagnostic_advice**: 书中在此要求：应找出并排除导致冷却液温度过高的原因。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p18:e1.  
- **may_indicate**: 表1-1把「EGR 系统故障（流量不正常）」列为「发动机爆燃」的可能原因之一（燃油系统组，第 7 项）。该项原文以“等”字收尾，所列不止于此。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p18:e1.  
- **has_cause_group**: 表1-1「发动机爆燃」行把所列原因按系统归类，其中「冷却系统」一组下面有 4 个条目。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p18:e1.  
- **may_indicate**: 表1-1把「冷却液不足、液面过低」列为「发动机爆燃」的可能原因之一（冷却系统组，第 1 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p18:e1.  
- **may_indicate**: 表1-1把「冷却液没有使用本田专用冷却液」列为「发动机爆燃」的可能原因之一（冷却系统组，第 2 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p18:e1.  
- **may_indicate**: 表1-1把「冷却系统排气不干净，系统内有气流堵塞」列为「发动机爆燃」的可能原因之一（冷却系统组，第 3 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p18:e1.  
- **may_indicate**: 表1-1把「电子风扇或其控制线路故障」列为「发动机爆燃」的可能原因之一（冷却系统组，第 4 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p18:e1.  
- **has_cause_group**: 表1-1「发动机爆燃」行把所列原因按系统归类，其中「发动机机械系统」一组下面有 3 个条目。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p18:e1.  
- **may_indicate**: 表1-1把「气缸压力不正常」列为「发动机爆燃」的可能原因之一（发动机机械系统组，第 1 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p18:e1.  
- **may_indicate**: 表1-1把「燃烧室有积炭，或气门密封面处有机油泄漏」列为「发动机爆燃」的可能原因之一（发动机机械系统组，第 2 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p18:e1.  
- **may_indicate**: 表1-1把「活塞、缸盖、凸轮轴安装不正确」列为「发动机爆燃」的可能原因之一（发动机机械系统组，第 3 项）。该项原文以“等”字收尾，所列不止于此。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p18:e1.  
- **may_indicate**: 表1-1把「变矩器及自动变速器故障」列为「发动机爆燃」的可能原因之一（未编号，也不归属任何系统分组）。该项原文以“等”字收尾，所列不止于此。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p18:e1.  
- **has_cause_group**: 表1-1「发动机缺火」行把所列原因按系统归类，其中「点火系统」一组下面有 5 个条目。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p18:e2.  
- **may_indicate**: 表1-1把「点火线圈及其线路故障」列为「发动机缺火」的可能原因之一（点火系统组，第 1 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p18:e2.  
- **may_indicate**: 表1-1把「火花塞损坏或型号不对」列为「发动机缺火」的可能原因之一（点火系统组，第 2 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p18:e2.  
- **may_indicate**: 表1-1把「CKP（曲轴位置）或 CMP（凸轮轴位置）传感器及其线路故障」列为「发动机缺火」的可能原因之一（点火系统组，第 3 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p18:e2.  
- **may_indicate**: 表1-1把「点火正时不对」列为「发动机缺火」的可能原因之一（点火系统组，第 4 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p18:e2.  
- **may_indicate**: 表1-1把「ECM/PCM 及其相关电路故障」列为「发动机缺火」的可能原因之一（点火系统组，第 5 项）。该项原文以“等”字收尾，所列不止于此。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p18:e2.  
- **has_cause_group**: 表1-1「发动机缺火」行把所列原因按系统归类，其中「燃油系统」一组下面有 5 个条目。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p18:e2.  
- **may_indicate**: 表1-1把「燃油压力异常」列为「发动机缺火」的可能原因之一（燃油系统组，第 1 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p18:e2.  
- **may_indicate**: 表1-1把「喷油器堵塞、发卡或损坏」列为「发动机缺火」的可能原因之一（燃油系统组，第 2 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p18:e2.  
- **may_indicate**: 表1-1把「燃油油品不良，含过多杂质、水分或酒精」列为「发动机缺火」的可能原因之一（燃油系统组，第 3 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p18:e2.  
- **may_indicate**: 表1-1把「燃油泵及燃油泵控制电路故障」列为「发动机缺火」的可能原因之一（燃油系统组，第 4 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p18:e2.  
- **may_indicate**: 表1-1把「燃油管路堵塞或泄漏」列为「发动机缺火」的可能原因之一（燃油系统组，第 5 项）。该项原文以“等”字收尾，所列不止于此。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p18:e2.  
- **has_cause_group**: 表1-1「发动机缺火」行把所列原因按系统归类，其中「发动机机械系统」一组下面有 5 个条目。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p18:e2.  
- **may_indicate**: 表1-1把「气门关闭不严」列为「发动机缺火」的可能原因之一（发动机机械系统组，第 1 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p18:e2.  
- **may_indicate**: 表1-1把「气缸压力不正常」列为「发动机缺火」的可能原因之一（发动机机械系统组，第 2 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p18:e2.  
- **may_indicate**: 表1-1把「进气歧管发生泄漏」列为「发动机缺火」的可能原因之一（发动机机械系统组，第 3 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p18:e2.  
- **may_indicate**: 表1-1把「气缸磨损过度」列为「发动机缺火」的可能原因之一（发动机机械系统组，第 4 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p18:e2.  
- **may_indicate**: 表1-1把「喷油器或火花塞密封不严」列为「发动机缺火」的可能原因之一（发动机机械系统组，第 5 项）。该项原文以“等”字收尾，所列不止于此。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p18:e2.  
- **has_cause_group**: 表1-1「发动机经济性差，油耗高」行把所列原因按系统归类，其中「点火系统」一组下面有 3 个条目。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p18:e3.  
- **may_indicate**: 表1-1把「点火线圈工作性能不稳定」列为「发动机经济性差，油耗高」的可能原因之一（点火系统组，第 1 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p18:e3.  
- **may_indicate**: 表1-1把「火花塞间隙不对或损坏」列为「发动机经济性差，油耗高」的可能原因之一（点火系统组，第 2 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p18:e3.  
- **may_indicate**: 表1-1把「CKP（曲轴位置）或 CMP（凸轮轴位置）传感器及其线路故障」列为「发动机经济性差，油耗高」的可能原因之一（点火系统组，第 3 项）。该项原文以“等”字收尾，所列不止于此。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p18:e3.  
- **has_cause_group**: 表1-1「发动机经济性差，油耗高」行把所列原因按系统归类，其中「燃油系统」一组下面有 10 个条目。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p19:e1.  
- **may_indicate**: 表1-1把「进气歧管绝对压力（MAP）传感器或其线路故障」列为「发动机经济性差，油耗高」的可能原因之一（燃油系统组，第 1 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p19:e1.  
- **may_indicate**: 表1-1把「燃油压力调节器故障」列为「发动机经济性差，油耗高」的可能原因之一（燃油系统组，第 2 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p19:e1.  
- **may_indicate**: 表1-1把「喷油器泄漏或雾化不正常」列为「发动机经济性差，油耗高」的可能原因之一（燃油系统组，第 3 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p19:e1.  
- **may_indicate**: 表1-1把「燃油管泄漏」列为「发动机经济性差，油耗高」的可能原因之一（燃油系统组，第 4 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p19:e1.  
- **may_indicate**: 表1-1把「发动机冷却液温度（ECT）传感器及其线路故障」列为「发动机经济性差，油耗高」的可能原因之一（燃油系统组，第 5 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p19:e1.  
- **may_indicate**: 表1-1把「进气温度（IAT）传感器故障」列为「发动机经济性差，油耗高」的可能原因之一（燃油系统组，第 6 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p19:e1.  
- **may_indicate**: 表1-1把「节气门位置传感器及其线路故障」列为「发动机经济性差，油耗高」的可能原因之一（燃油系统组，第 7 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p19:e1.  
- **may_indicate**: 表1-1把「爆燃传感器及其线路故障」列为「发动机经济性差，油耗高」的可能原因之一（燃油系统组，第 8 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p19:e1.  
- **may_indicate**: 表1-1把「怠速控制系统故障」列为「发动机经济性差，油耗高」的可能原因之一（燃油系统组，第 9 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p19:e1.  
- **may_indicate**: 表1-1把「ECM/PCM 及其相关电路故障」列为「发动机经济性差，油耗高」的可能原因之一（燃油系统组，第 10 项）。该项原文以“等”字收尾，所列不止于此。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p19:e1.  
- **has_cause_group**: 表1-1「发动机经济性差，油耗高」行把所列原因按系统归类，其中「发动机机械系统」一组下面有 5 个条目。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p19:e1.  
- **may_indicate**: 表1-1把「气门关闭不严」列为「发动机经济性差，油耗高」的可能原因之一（发动机机械系统组，第 1 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p19:e1.  
- **may_indicate**: 表1-1把「气缸压力不正常」列为「发动机经济性差，油耗高」的可能原因之一（发动机机械系统组，第 2 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p19:e1.  
- **may_indicate**: 表1-1把「进气歧管发生泄漏」列为「发动机经济性差，油耗高」的可能原因之一（发动机机械系统组，第 3 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p19:e1.  
- **may_indicate**: 表1-1把「气缸磨损过度」列为「发动机经济性差，油耗高」的可能原因之一（发动机机械系统组，第 4 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p19:e1.  
- **may_indicate**: 表1-1把「喷油器或火花塞密封不严」列为「发动机经济性差，油耗高」的可能原因之一（发动机机械系统组，第 5 项）。该项原文以“等”字收尾，所列不止于此。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p19:e1.  
- **may_indicate**: 表1-1把「蓄电池电压故障」列为「发动机转不动」的可能原因之一（第 1 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p19:e2.  
- **may_indicate**: 表1-1把「点火开关及其相关电路故障」列为「发动机转不动」的可能原因之一（第 2 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p19:e2.  
- **may_indicate**: 表1-1把「起动机、继电器及其相关电路故障」列为「发动机转不动」的可能原因之一（第 3 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p19:e2.  
- **may_indicate**: 表1-1把「ECM/PCM 及其相关电路故障」列为「发动机转不动」的可能原因之一（第 4 项）。该项原文以“等”字收尾，所列不止于此。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p19:e2.  
- **has_cause_group**: 表1-1「发动机能转动但初期不能燃烧」行把所列原因按系统归类，其中「点火系统」一组下面有 7 个条目。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p19:e3.  
- **may_indicate**: 表1-1把「蓄电池故障」列为「发动机能转动但初期不能燃烧」的可能原因之一（点火系统组，第 1 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p19:e3.  
- **may_indicate**: 表1-1把「起动开关及其相关电路故障」列为「发动机能转动但初期不能燃烧」的可能原因之一（点火系统组，第 2 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p19:e3.  
- **may_indicate**: 表1-1把「CKP（曲轴位置）或 CMP（凸轮轴位置）传感器及其线路故障」列为「发动机能转动但初期不能燃烧」的可能原因之一（点火系统组，第 3 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p19:e3.  
- **may_indicate**: 表1-1把「点火线圈损坏或其相关电路故障」列为「发动机能转动但初期不能燃烧」的可能原因之一（点火系统组，第 4 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p19:e3.  
- **may_indicate**: 表1-1把「火花塞故障」列为「发动机能转动但初期不能燃烧」的可能原因之一（点火系统组，第 5 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p19:e3.  
- **may_indicate**: 表1-1把「点火正时不对」列为「发动机能转动但初期不能燃烧」的可能原因之一（点火系统组，第 6 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p19:e3.  
- **may_indicate**: 表1-1把「ECM/PCM 及其相关电路故障」列为「发动机能转动但初期不能燃烧」的可能原因之一（点火系统组，第 7 项）。该项原文以“等”字收尾，所列不止于此。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p19:e3.  
- **has_cause_group**: 表1-1「发动机能转动但初期不能燃烧」行把所列原因按系统归类，其中「燃油系统」一组下面有 10 个条目。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p19:e3.  
- **may_indicate**: 表1-1把「各连接软管泄漏或损坏」列为「发动机能转动但初期不能燃烧」的可能原因之一（燃油系统组，第 1 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p19:e3.  
- **may_indicate**: 表1-1把「进气歧管绝对压力（MAP）传感器或其线路故障」列为「发动机能转动但初期不能燃烧」的可能原因之一（燃油系统组，第 2 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p19:e3.  
- **may_indicate**: 表1-1把「怠速控制系统及其相关电路故障」列为「发动机能转动但初期不能燃烧」的可能原因之一（燃油系统组，第 3 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p19:e3.  
- **may_indicate**: 表1-1把「燃油泵故障」列为「发动机能转动但初期不能燃烧」的可能原因之一（燃油系统组，第 4 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p19:e3.  
- **may_indicate**: 表1-1把「主继电器及其相关电路故障」列为「发动机能转动但初期不能燃烧」的可能原因之一（燃油系统组，第 5 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p19:e3.  
- **may_indicate**: 表1-1把「燃油压力调节器故障」列为「发动机能转动但初期不能燃烧」的可能原因之一（燃油系统组，第 6 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p19:e3.  
- **may_indicate**: 表1-1把「燃油泵滤网堵塞」列为「发动机能转动但初期不能燃烧」的可能原因之一（燃油系统组，第 7 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p19:e3.  
- **may_indicate**: 表1-1把「油管泄漏或变形」列为「发动机能转动但初期不能燃烧」的可能原因之一（燃油系统组，第 8 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p19:e3.  
- **may_indicate**: 表1-1把「喷油器损坏或堵塞」列为「发动机能转动但初期不能燃烧」的可能原因之一（燃油系统组，第 9 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p19:e3.  
- **may_indicate**: 表1-1把「ECM/PCM 及其相关电路故障」列为「发动机能转动但初期不能燃烧」的可能原因之一（燃油系统组，第 10 项）。该项原文以“等”字收尾，所列不止于此。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p19:e3.  
- **has_cause_group**: 表1-1「发动机能转动但初期不能燃烧」行在系统分组列的位置另有一个标题为「气缸压力不正常」的子行，其右栏列出 3 个条目。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p19:e3.  
- **may_indicate**: 表1-1把「气缸过度磨损」列为「发动机能转动但初期不能燃烧」的可能原因之一（「气缸压力不正常」子组，未编号条目）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p19:e3.  
- **may_indicate**: 表1-1把「配气机构密封不严」列为「发动机能转动但初期不能燃烧」的可能原因之一（「气缸压力不正常」子组，未编号条目）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p19:e3.  
- **may_indicate**: 表1-1把「气缸盖或气缸缸体变形」列为「发动机能转动但初期不能燃烧」的可能原因之一（「气缸压力不正常」子组，未编号条目）。该项原文以“等”字收尾，所列不止于此。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p19:e3.  
- **has_cause_group**: 表1-1「燃烧不完全」行把所列原因按系统归类，其中「点火系统」一组下面有 4 个条目。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e1.  
- **may_indicate**: 表1-1把「CKP（曲轴位置）或 CMP（凸轮轴位置）传感器及其线路故障」列为「燃烧不完全」的可能原因之一（点火系统组，第 1 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e1.  
- **may_indicate**: 表1-1把「爆燃传感器及其线路故障」列为「燃烧不完全」的可能原因之一（点火系统组，第 2 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e1.  
- **may_indicate**: 表1-1把「点火线圈损坏或其相关电路故障」列为「燃烧不完全」的可能原因之一（点火系统组，第 3 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e1.  
- **may_indicate**: 表1-1把「火花塞故障」列为「燃烧不完全」的可能原因之一（点火系统组，第 4 项）。该项原文以“等”字收尾，所列不止于此。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e1.  
- **has_cause_group**: 表1-1「燃烧不完全」行把所列原因按系统归类，其中「燃油系统」一组下面有 8 个条目。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e1.  
- **may_indicate**: 表1-1把「真空软管泄漏」列为「燃烧不完全」的可能原因之一（燃油系统组，第 1 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e1.  
- **may_indicate**: 表1-1把「空气滤清器堵塞」列为「燃烧不完全」的可能原因之一（燃油系统组，第 2 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e1.  
- **may_indicate**: 表1-1把「怠速控制系统及其相关电路故障」列为「燃烧不完全」的可能原因之一（燃油系统组，第 3 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e1.  
- **may_indicate**: 表1-1把「燃油泵故障」列为「燃烧不完全」的可能原因之一（燃油系统组，第 4 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e1.  
- **may_indicate**: 表1-1把「燃油压力调节器故障」列为「燃烧不完全」的可能原因之一（燃油系统组，第 5 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e1.  
- **may_indicate**: 表1-1把「燃油泵滤网堵塞」列为「燃烧不完全」的可能原因之一（燃油系统组，第 6 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e1.  
- **may_indicate**: 表1-1把「喷油器及其线路故障」列为「燃烧不完全」的可能原因之一（燃油系统组，第 7 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e1.  
- **may_indicate**: 表1-1把「发动机冷却液温度（ECT）传感器及其线路故障」列为「燃烧不完全」的可能原因之一（燃油系统组，第 8 项）。该项原文以“等”字收尾，所列不止于此。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e1.  
- **has_cause_group**: 表1-1「燃烧不完全」行在系统分组列的位置另有一个标题为「气缸压力不正常」的子行，其右栏列出 4 个条目。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e1.  
- **may_indicate**: 表1-1把「气缸过度磨损」列为「燃烧不完全」的可能原因之一（「气缸压力不正常」子组，未编号条目）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e1.  
- **may_indicate**: 表1-1把「配气机构密封不严」列为「燃烧不完全」的可能原因之一（「气缸压力不正常」子组，未编号条目）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e1.  
- **may_indicate**: 表1-1把「气缸盖或气缸缸体变形」列为「燃烧不完全」的可能原因之一（「气缸压力不正常」子组，未编号条目）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e1.  
- **may_indicate**: 表1-1把「气缸垫密封不严」列为「燃烧不完全」的可能原因之一（「气缸压力不正常」子组，未编号条目）。该项原文以“等”字收尾，所列不止于此。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e1.  
- **has_cause_group**: 表1-1「常温起动困难」行把所列原因按系统归类，其中「点火系统」一组下面有 4 个条目。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e2.  
- **may_indicate**: 表1-1把「CKP（曲轴位置）或 CMP（凸轮轴位置）传感器及其线路故障」列为「常温起动困难」的可能原因之一（点火系统组，第 1 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e2.  
- **may_indicate**: 表1-1把「点火线圈及其线路故障」列为「常温起动困难」的可能原因之一（点火系统组，第 2 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e2.  
- **may_indicate**: 表1-1把「火花塞故障」列为「常温起动困难」的可能原因之一（点火系统组，第 3 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e2.  
- **may_indicate**: 表1-1把「点火控制信号或其相关线路故障」列为「常温起动困难」的可能原因之一（点火系统组，第 4 项）。该项原文以“等”字收尾，所列不止于此。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e2.  
- **has_cause_group**: 表1-1「常温起动困难」行把所列原因按系统归类，其中「燃油系统」一组下面有 7 个条目。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e2.  
- **may_indicate**: 表1-1把「燃油压力调节器故障」列为「常温起动困难」的可能原因之一（燃油系统组，第 1 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e2.  
- **may_indicate**: 表1-1把「燃油泵滤网堵塞」列为「常温起动困难」的可能原因之一（燃油系统组，第 2 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e2.  
- **may_indicate**: 表1-1把「喷油器堵塞或雾化不良」列为「常温起动困难」的可能原因之一（燃油系统组，第 3 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e2.  
- **may_indicate**: 表1-1把「怠速控制系统故障」列为「常温起动困难」的可能原因之一（燃油系统组，第 4 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e2.  
- **may_indicate**: 表1-1把「发动机冷却液温度（ECT）传感器及其线路故障」列为「常温起动困难」的可能原因之一（燃油系统组，第 5 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e2.  
- **may_indicate**: 表1-1把「MAF（空气质量流量）或 IAT（进气温度）传感器及其线路故障」列为「常温起动困难」的可能原因之一（燃油系统组，第 6 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e2.  
- **may_indicate**: 表1-1把「空气滤清器堵塞」列为「常温起动困难」的可能原因之一（燃油系统组，第 7 项）。该项原文以“等”字收尾，所列不止于此。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e2.  
- **has_cause_group**: 表1-1「常温起动困难」行在系统分组列的位置另有一个标题为「气缸压力不正常」的子行，其右栏列出 4 个条目。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e2.  
- **may_indicate**: 表1-1把「气缸过度磨损」列为「常温起动困难」的可能原因之一（「气缸压力不正常」子组，未编号条目）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e2.  
- **may_indicate**: 表1-1把「配气机构密封不严」列为「常温起动困难」的可能原因之一（「气缸压力不正常」子组，未编号条目）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e2.  
- **may_indicate**: 表1-1把「气缸盖或气缸缸体变形」列为「常温起动困难」的可能原因之一（「气缸压力不正常」子组，未编号条目）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e2.  
- **may_indicate**: 表1-1把「气缸垫密封损坏」列为「常温起动困难」的可能原因之一（「气缸压力不正常」子组，未编号条目）。该项原文以“等”字收尾，所列不止于此。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e2.  
- **has_cause_group**: 表1-1「冷起动困难」行把所列原因按系统归类，其中「点火系统」一组下面有 3 个条目。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e3.  
- **may_indicate**: 表1-1把「点火线圈工作性能不稳定」列为「冷起动困难」的可能原因之一（点火系统组，第 1 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e3.  
- **may_indicate**: 表1-1把「火花塞故障」列为「冷起动困难」的可能原因之一（点火系统组，第 2 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e3.  
- **may_indicate**: 表1-1把「点火信号及其线路故障」列为「冷起动困难」的可能原因之一（点火系统组，第 3 项）。该项原文以“等”字收尾，所列不止于此。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e3.  
- **has_cause_group**: 表1-1「冷起动困难」行把所列原因按系统归类，其中「燃油系统」一组下面有 9 个条目。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e3.  
- **may_indicate**: 表1-1把「燃油质量不过关」列为「冷起动困难」的可能原因之一（燃油系统组，第 1 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e3.  
- **may_indicate**: 表1-1把「燃油压力调节器故障」列为「冷起动困难」的可能原因之一（燃油系统组，第 2 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e3.  
- **may_indicate**: 表1-1把「燃油泵滤网堵塞」列为「冷起动困难」的可能原因之一（燃油系统组，第 3 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e3.  
- **may_indicate**: 表1-1把「喷油器故障」列为「冷起动困难」的可能原因之一（燃油系统组，第 4 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e3.  
- **may_indicate**: 表1-1把「燃油泵故障」列为「冷起动困难」的可能原因之一（燃油系统组，第 5 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e3.  
- **may_indicate**: 表1-1把「发动机冷却液温度（ECT）传感器及其线路故障」列为「冷起动困难」的可能原因之一（燃油系统组，第 6 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e3.  
- **may_indicate**: 表1-1把「MAF（空气质量流量）或 IAT（进气温度）传感器及其线路故障」列为「冷起动困难」的可能原因之一（燃油系统组，第 7 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e3.  
- **may_indicate**: 表1-1把「空气滤清器堵塞」列为「冷起动困难」的可能原因之一（燃油系统组，第 8 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e3.  
- **may_indicate**: 表1-1把「ECM/PCM 及其相关电路故障」列为「冷起动困难」的可能原因之一（燃油系统组，第 9 项）。该项原文以“等”字收尾，所列不止于此。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e3.  
- **has_cause_group**: 表1-1「热起动困难」行把所列原因按系统归类，其中「点火系统」一组下面有 3 个条目。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p21:e1.  
- **may_indicate**: 表1-1把「点火线圈工作性能不稳定」列为「热起动困难」的可能原因之一（点火系统组，第 1 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p21:e1.  
- **may_indicate**: 表1-1把「火花塞故障」列为「热起动困难」的可能原因之一（点火系统组，第 2 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p21:e1.  
- **may_indicate**: 表1-1把「点火信号及其线路故障」列为「热起动困难」的可能原因之一（点火系统组，第 3 项）。该项原文以“等”字收尾，所列不止于此。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p21:e1.  
- **has_cause_group**: 表1-1「热起动困难」行把所列原因按系统归类，其中「燃油系统」一组下面有 10 个条目。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p21:e1.  
- **may_indicate**: 表1-1把「真空管路泄漏」列为「热起动困难」的可能原因之一（燃油系统组，第 1 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p21:e1.  
- **may_indicate**: 表1-1把「怠速控制系统故障」列为「热起动困难」的可能原因之一（燃油系统组，第 2 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p21:e1.  
- **may_indicate**: 表1-1把「燃油压力调节器故障」列为「热起动困难」的可能原因之一（燃油系统组，第 3 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p21:e1.  
- **may_indicate**: 表1-1把「燃油泵滤网堵塞」列为「热起动困难」的可能原因之一（燃油系统组，第 4 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p21:e1.  
- **may_indicate**: 表1-1把「喷油器堵塞或雾化不良」列为「热起动困难」的可能原因之一（燃油系统组，第 5 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p21:e1.  
- **may_indicate**: 表1-1把「燃油泵故障」列为「热起动困难」的可能原因之一（燃油系统组，第 6 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p21:e1.  
- **may_indicate**: 表1-1把「发动机冷却液温度（ECT）传感器及其线路故障」列为「热起动困难」的可能原因之一（燃油系统组，第 7 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p21:e1.  
- **may_indicate**: 表1-1把「MAF（空气质量流量）或 IAT（进气温度）传感器及其线路故障」列为「热起动困难」的可能原因之一（燃油系统组，第 8 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p21:e1.  
- **may_indicate**: 表1-1把「空气滤清器堵塞」列为「热起动困难」的可能原因之一（燃油系统组，第 9 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p21:e1.  
- **may_indicate**: 表1-1把「ECM/PCM 及其相关电路故障」列为「热起动困难」的可能原因之一（燃油系统组，第 10 项）。该项原文以“等”字收尾，所列不止于此。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p21:e1.  
- **has_cause_group**: 表1-1「怠速不稳」行把所列原因按系统归类，其中「点火系统」一组下面有 4 个条目。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p21:e2.  
- **may_indicate**: 表1-1把「点火线圈工作性能不稳定」列为「怠速不稳」的可能原因之一（点火系统组，第 1 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p21:e2.  
- **may_indicate**: 表1-1把「火花塞故障」列为「怠速不稳」的可能原因之一（点火系统组，第 2 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p21:e2.  
- **may_indicate**: 表1-1把「点火正时不对」列为「怠速不稳」的可能原因之一（点火系统组，第 3 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p21:e2.  
- **may_indicate**: 表1-1把「CKP（曲轴位置）或 CMP（凸轮轴位置）传感器及其线路故障」列为「怠速不稳」的可能原因之一（点火系统组，第 4 项）。该项原文以“等”字收尾，所列不止于此。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p21:e2.  
- **has_cause_group**: 表1-1「怠速不稳」行把所列原因按系统归类，其中「燃油系统」一组下面有 13 个条目。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p21:e2.  
- **may_indicate**: 表1-1把「燃油压力调节器故障」列为「怠速不稳」的可能原因之一（燃油系统组，第 1 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p21:e2.  
- **may_indicate**: 表1-1把「燃油泵滤网堵塞」列为「怠速不稳」的可能原因之一（燃油系统组，第 2 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p21:e2.  
- **may_indicate**: 表1-1把「喷油器损坏或雾化不良」列为「怠速不稳」的可能原因之一（燃油系统组，第 3 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p21:e2.  
- **may_indicate**: 表1-1把「燃油质量不过关」列为「怠速不稳」的可能原因之一（燃油系统组，第 4 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p21:e2.  
- **may_indicate**: 表1-1把「发动机冷却液温度（ECT）传感器及其线路故障」列为「怠速不稳」的可能原因之一（燃油系统组，第 5 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p21:e2.  
- **may_indicate**: 表1-1把「进气温度（IAT）传感器及其线路故障」列为「怠速不稳」的可能原因之一（燃油系统组，第 6 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p21:e2.  
- **may_indicate**: 表1-1把「进气歧管绝对压力（MAP）传感器或其线路故障」列为「怠速不稳」的可能原因之一（燃油系统组，第 7 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p21:e2.  
- **may_indicate**: 表1-1把「节气门位置传感器及其线路故障」列为「怠速不稳」的可能原因之一（燃油系统组，第 8 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p21:e2.  
- **may_indicate**: 表1-1把「副热氧传感器（副HO2S（S2））与空燃比（A/F）传感器及其线路故障」列为「怠速不稳」的可能原因之一（燃油系统组，第 9 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p21:e2.  
- **may_indicate**: 表1-1把「EGR 系统及其线路故障」列为「怠速不稳」的可能原因之一（燃油系统组，第 10 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p21:e2.  
- **may_indicate**: 表1-1把「曲轴箱强制通风（PCV）系统及其控制线路故障」列为「怠速不稳」的可能原因之一（燃油系统组，第 11 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p21:e2.  
- **may_indicate**: 表1-1把「怠速控制系统故障」列为「怠速不稳」的可能原因之一（燃油系统组，第 12 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p21:e2.  
- **may_indicate**: 表1-1把「ECM/PCM 及其相关电路故障」列为「怠速不稳」的可能原因之一（燃油系统组，第 13 项）。该项原文以“等”字收尾，所列不止于此。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p21:e2.  
- **has_cause_group**: 表1-1「怠速不稳」行把所列原因按系统归类，其中「机械系统」一组下面有 4 个条目。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p21:e2.  
- **may_indicate**: 表1-1把「气门关闭不严」列为「怠速不稳」的可能原因之一（机械系统组，第 1 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p21:e2.  
- **may_indicate**: 表1-1把「进气歧管发生泄漏」列为「怠速不稳」的可能原因之一（机械系统组，第 2 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p21:e2.  
- **may_indicate**: 表1-1把「气缸磨损过度」列为「怠速不稳」的可能原因之一（机械系统组，第 3 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p21:e2.  
- **may_indicate**: 表1-1把「喷油器或火花塞密封不严」列为「怠速不稳」的可能原因之一（机械系统组，第 4 项）。该项原文以“等”字收尾，所列不止于此。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p21:e2.  
- **may_indicate**: 表1-1把「燃油质量不过关」列为「发动机爆燃」的可能原因之一（第 1 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p22:e1.  
- **may_indicate**: 表1-1把「爆燃传感器及其线路故障」列为「发动机爆燃」的可能原因之一（第 2 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p22:e1.  
- **may_indicate**: 表1-1把「喷油器堵塞或损坏」列为「发动机爆燃」的可能原因之一（第 3 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p22:e1.  
- **may_indicate**: 表1-1把「火花塞间隙不对或损坏」列为「发动机爆燃」的可能原因之一（第 4 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p22:e1.  
- **may_indicate**: 表1-1把「燃烧室内积炭严重」列为「发动机爆燃」的可能原因之一（第 5 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p22:e1.  
- **may_indicate**: 表1-1把「CKP（曲轴位置）或 CMP（凸轮轴位置）传感器及其线路故障」列为「发动机爆燃」的可能原因之一（第 6 项）。该项原文以“等”字收尾，所列不止于此。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p22:e1.  
- **may_indicate**: 表1-1把「ECM/PCM 及其相关电路故障」列为「发动机爆燃」的可能原因之一（第 7 项）。该项原文以“等”字收尾，所列不止于此。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p22:e1.  
- **may_indicate**: 表1-1把「加速踏板位置（APP）传感器故障，或是节气门拉索的调整不当」列为「怠速转速太高」的可能原因之一（第 1 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p22:e2.  
- **may_indicate**: 表1-1把「发动机冷却液温度（ECT）传感器及其线路故障」列为「怠速转速太高」的可能原因之一（第 2 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p22:e2.  
- **may_indicate**: 表1-1把「VTEC 装置故障」列为「怠速转速太高」的可能原因之一（第 3 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p22:e2.  
- **may_indicate**: 表1-1把「进气温度（IAT）传感器及其线路故障」列为「怠速转速太高」的可能原因之一（第 4 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p22:e2.  
- **may_indicate**: 表1-1把「怠速控制系统故障」列为「怠速转速太高」的可能原因之一（第 5 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p22:e2.  
- **may_indicate**: 表1-1把「节气门位置传感器及其线路故障」列为「怠速转速太高」的可能原因之一（第 6 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p22:e2.  
- **may_indicate**: 表1-1把「空调（A/C）压缩机离合器继电器故障，或空调（A/C）开关故障」列为「怠速转速太高」的可能原因之一（第 7 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p22:e2.  
- **may_indicate**: 表1-1把「燃油蒸发排放（EVAP）控制系统故障」列为「怠速转速太高」的可能原因之一（第 8 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p22:e2.  
- **may_indicate**: 表1-1把「喷油器堵塞或损坏」列为「怠速转速太高」的可能原因之一（第 9 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p22:e2.  
- **may_indicate**: 表1-1把「ECM/PCM 及其相关电路故障」列为「怠速转速太高」的可能原因之一（第 10 项）。该项原文以“等”字收尾，所列不止于此。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p22:e2.  
- **may_indicate**: 表1-1把「发动机冷却液温度（ECT）传感器及其线路故障」列为「怠速转速太低」的可能原因之一（第 1 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p22:e3.  
- **may_indicate**: 表1-1把「进气软管泄漏」列为「怠速转速太低」的可能原因之一（第 2 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p22:e3.  
- **may_indicate**: 表1-1把「进气歧管绝对压力（MAP）传感器或其线路故障」列为「怠速转速太低」的可能原因之一（第 3 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p22:e3.  
- **may_indicate**: 表1-1把「燃油泵故障」列为「怠速转速太低」的可能原因之一（第 4 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p22:e3.  
- **may_indicate**: 表1-1把「燃油压力调节器故障」列为「怠速转速太低」的可能原因之一（第 5 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p22:e3.  
- **may_indicate**: 表1-1把「喷油器堵塞或工作不良」列为「怠速转速太低」的可能原因之一（第 6 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p22:e3.  
- **may_indicate**: 表1-1把「EGR 系统及其线路故障」列为「怠速转速太低」的可能原因之一（第 7 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p22:e3.  
- **may_indicate**: 表1-1把「ECM/PCM 及其相关电路故障」列为「怠速转速太低」的可能原因之一（第 8 项）。该项原文以“等”字收尾，所列不止于此。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p22:e3.  
- **has_cause_group**: 表1-1「排气管“放炮”」行把所列原因按系统归类，其中「点火系统」一组下面有 3 个条目。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p22:e4.  
- **may_indicate**: 表1-1把「点火线圈工作性能不稳定」列为「排气管“放炮”」的可能原因之一（点火系统组，第 1 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p22:e4.  
- **may_indicate**: 表1-1把「火花塞间隙不对或损坏」列为「排气管“放炮”」的可能原因之一（点火系统组，第 2 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p22:e4.  
- **may_indicate**: 表1-1把「CKP（曲轴位置）或 CMP（凸轮轴位置）传感器及其线路故障」列为「排气管“放炮”」的可能原因之一（点火系统组，第 3 项）。该项原文以“等”字收尾，所列不止于此。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p22:e4.  
- **has_cause_group**: 表1-1「排气管“放炮”」行把所列原因按系统归类，其中「燃油系统」一组下面有 9 个条目。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p22:e4.  
- **may_indicate**: 表1-1把「进气歧管绝对压力（MAP）传感器或其线路故障」列为「排气管“放炮”」的可能原因之一（燃油系统组，第 1 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p22:e4.  
- **may_indicate**: 表1-1把「燃油压力调节器故障」列为「排气管“放炮”」的可能原因之一（燃油系统组，第 2 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p22:e4.  
- **may_indicate**: 表1-1把「喷油器不工作或损坏」列为「排气管“放炮”」的可能原因之一（燃油系统组，第 3 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p22:e4.  
- **may_indicate**: 表1-1把「发动机冷却液温度（ECT）传感器及其线路故障」列为「排气管“放炮”」的可能原因之一（燃油系统组，第 4 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p22:e4.  
- **may_indicate**: 表1-1把「进气温度（IAT）传感器故障」列为「排气管“放炮”」的可能原因之一（燃油系统组，第 5 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p22:e4.  
- **may_indicate**: 表1-1把「节气门位置传感器及其线路故障」列为「排气管“放炮”」的可能原因之一（燃油系统组，第 6 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p22:e4.  
- **may_indicate**: 表1-1把「爆燃传感器及其线路故障」列为「排气管“放炮”」的可能原因之一（燃油系统组，第 7 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p22:e4.  
- **may_indicate**: 表1-1把「怠速控制系统故障」列为「排气管“放炮”」的可能原因之一（燃油系统组，第 8 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p22:e4.  
- **may_indicate**: 表1-1把「ECM/PCM 及其相关电路故障」列为「排气管“放炮”」的可能原因之一（燃油系统组，第 9 项）。该项原文以“等”字收尾，所列不止于此。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p22:e4.  
- **has_cause_group**: 表1-1「发动机回火」行把所列原因按系统归类，其中「机械系统」一组下面有 3 个条目。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p23:e1.  
- **may_indicate**: 表1-1把「气门关闭不严」列为「发动机回火」的可能原因之一（机械系统组，第 1 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p23:e1.  
- **may_indicate**: 表1-1把「正时不对」列为「发动机回火」的可能原因之一（机械系统组，第 2 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p23:e1.  
- **may_indicate**: 表1-1把「喷油器或火花塞密封不严」列为「发动机回火」的可能原因之一（机械系统组，第 3 项）。该项原文以“等”字收尾，所列不止于此。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p23:e1.  
- **has_cause_group**: 表1-1「发动机回火」行把所列原因按系统归类，其中「燃油系统」一组下面有 12 个条目。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p23:e1.  
- **may_indicate**: 表1-1把「进气歧管绝对压力（MAP）传感器或其线路故障」列为「发动机回火」的可能原因之一（燃油系统组，第 1 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p23:e1.  
- **may_indicate**: 表1-1把「燃油压力调节器故障」列为「发动机回火」的可能原因之一（燃油系统组，第 2 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p23:e1.  
- **may_indicate**: 表1-1把「喷油器损坏或其相关线路故障」列为「发动机回火」的可能原因之一（燃油系统组，第 3 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p23:e1.  
- **may_indicate**: 表1-1把「燃油泵故障」列为「发动机回火」的可能原因之一（燃油系统组，第 4 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p23:e1.  
- **may_indicate**: 表1-1把「燃油泵滤网堵塞」列为「发动机回火」的可能原因之一（燃油系统组，第 5 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p23:e1.  
- **may_indicate**: 表1-1把「发动机冷却液温度（ECT）传感器及其线路故障」列为「发动机回火」的可能原因之一（燃油系统组，第 6 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p23:e1.  
- **may_indicate**: 表1-1把「进气温度（IAT）传感器故障」列为「发动机回火」的可能原因之一（燃油系统组，第 7 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p23:e1.  
- **may_indicate**: 表1-1把「节气门位置传感器及其线路故障」列为「发动机回火」的可能原因之一（燃油系统组，第 8 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p23:e1.  
- **may_indicate**: 表1-1把「节气门体过脏或损坏」列为「发动机回火」的可能原因之一（燃油系统组，第 9 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p23:e1.  
- **may_indicate**: 表1-1把「副热氧传感器（副HO2S（S2））与空燃比（A/F）传感器及其线路故障」列为「发动机回火」的可能原因之一（燃油系统组，第 10 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p23:e1.  
- **may_indicate**: 表1-1把「燃油管路泄漏」列为「发动机回火」的可能原因之一（燃油系统组，第 11 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p23:e1.  
- **may_indicate**: 表1-1把「ECM/PCM 及其相关电路故障」列为「发动机回火」的可能原因之一（燃油系统组，第 12 项）。该项原文以“等”字收尾，所列不止于此。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p23:e1.  
- **has_cause_group**: 表1-1「发动机回火」行把所列原因按系统归类，其中「点火系统」一组下面有 1 个条目。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p23:e1.  
- **may_indicate**: 表1-1把「CKP（曲轴位置）或 CMP（凸轮轴位置）传感器及其线路故障」列为「发动机回火」的可能原因之一（点火系统组，未编号条目）。该项原文以“等”字收尾，所列不止于此。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p23:e1.  
- **has_cause_group**: 表1-1「加速时发抖」行把所列原因按系统归类，其中「机械部分」一组下面有 2 个条目。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p23:e2.  
- **may_indicate**: 表1-1把「离合器打滑」列为「加速时发抖」的可能原因之一（机械部分组，第 1 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p23:e2.  
- **may_indicate**: 表1-1把「变速器轴松旷、制动器拖滞」列为「加速时发抖」的可能原因之一（机械部分组，第 2 项）。该项原文以“等”字收尾，所列不止于此。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p23:e2.  
- **has_cause_group**: 表1-1「加速时发抖」行把所列原因按系统归类，其中「燃油系统」一组下面有 10 个条目。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p23:e2.  
- **may_indicate**: 表1-1把「燃油质量不过关」列为「加速时发抖」的可能原因之一（燃油系统组，第 1 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p23:e2.  
- **may_indicate**: 表1-1把「燃油泵损坏」列为「加速时发抖」的可能原因之一（燃油系统组，第 2 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p23:e2.  
- **may_indicate**: 表1-1把「喷油器堵塞」列为「加速时发抖」的可能原因之一（燃油系统组，第 3 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p23:e2.  
- **may_indicate**: 表1-1把「燃油压力调节器故障」列为「加速时发抖」的可能原因之一（燃油系统组，第 4 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p23:e2.  
- **may_indicate**: 表1-1把「空气滤清器堵塞」列为「加速时发抖」的可能原因之一（燃油系统组，第 5 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p23:e2.  
- **may_indicate**: 表1-1把「发动机冷却液温度（ECT）传感器及其线路故障」列为「加速时发抖」的可能原因之一（燃油系统组，第 6 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p23:e2.  
- **may_indicate**: 表1-1把「进气温度（IAT）传感器及其线路故障」列为「加速时发抖」的可能原因之一（燃油系统组，第 7 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p23:e2.  
- **may_indicate**: 表1-1把「节气门位置传感器故障」列为「加速时发抖」的可能原因之一（燃油系统组，第 8 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p23:e2.  
- **may_indicate**: 表1-1把「怠速控制系统故障」列为「加速时发抖」的可能原因之一（燃油系统组，第 9 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p23:e2.  
- **may_indicate**: 表1-1把「爆燃传感器及其线路故障」列为「加速时发抖」的可能原因之一（燃油系统组，第 10 项）。该项原文以“等”字收尾，所列不止于此。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p23:e2.  
- **has_cause_group**: 表1-1「加速时发抖」行把所列原因按系统归类，其中「点火系统」一组下面有 3 个条目。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p23:e2.  
- **may_indicate**: 表1-1把「CKP（曲轴位置）或 CMP（凸轮轴位置）传感器及其线路故障」列为「加速时发抖」的可能原因之一（点火系统组，第 1 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p23:e2.  
- **may_indicate**: 表1-1把「点火线圈及其线路故障」列为「加速时发抖」的可能原因之一（点火系统组，第 2 项）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p23:e2.  
- **may_indicate**: 表1-1把「火花塞损坏、型号不对或间隙过大或过小」列为「加速时发抖」的可能原因之一（点火系统组，第 3 项）。该项原文以“等”字收尾，所列不止于此。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p23:e2.  
- **may_indicate**: 按表1-1两栏的对应关系，以「气缸压力不正常」为标题的子行其右栏列有「气缸过度磨损」，据此登记为气缸压力不正常的一个可能来源（共 3 处，第一个见「发动机能转动但初期不能燃烧」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p19:e3, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e2.  
- **may_indicate**: 按表1-1两栏的对应关系，以「气缸压力不正常」为标题的子行其右栏列有「配气机构密封不严」，据此登记为气缸压力不正常的一个可能来源（共 3 处，第一个见「发动机能转动但初期不能燃烧」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p19:e3, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e2.  
- **may_indicate**: 按表1-1两栏的对应关系，以「气缸压力不正常」为标题的子行其右栏列有「气缸盖或气缸缸体变形」，据此登记为气缸压力不正常的一个可能来源（共 3 处，第一个见「发动机能转动但初期不能燃烧」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p19:e3, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e2.  
- **may_indicate**: 按表1-1两栏的对应关系，以「气缸压力不正常」为标题的子行其右栏列有「气缸垫密封不严」，据此登记为气缸压力不正常的一个可能来源（见「燃烧不完全」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e1.  
- **may_indicate**: 按表1-1两栏的对应关系，以「气缸压力不正常」为标题的子行其右栏列有「气缸垫密封损坏」，据此登记为气缸压力不正常的一个可能来源（见「常温起动困难」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e2.  
- **involves_component**: 表1-1的原因项「机油泵压力过低」所指的部件包括机油泵（该原因项见于「主轴承噪声」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p14:e3.  
- **involves_component**: 表1-1的原因项「机油太稀，或机油及机油滤清器太脏」所指的部件包括机油滤清器（该原因项见于 2 个现象行，第一个是「主轴承噪声」）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p14:e3, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p14:e4.  
- **involves_component**: 表1-1的原因项「主轴承间隙太大」所指的部件包括主轴承（该原因项见于「主轴承噪声」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p14:e3.  
- **involves_component**: 表1-1的原因项「曲轴端隙太大」所指的部件包括曲轴（该原因项见于「主轴承噪声」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p14:e3.  
- **involves_component**: 表1-1的原因项「曲轴轴颈失圆（圆度超差）」所指的部件包括曲轴轴颈（该原因项见于 2 个现象行，第一个是「主轴承噪声」）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p14:e3, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p14:e4.  
- **involves_component**: 表1-1的原因项「飞轮或变矩器太松」所指的部件包括飞轮（该原因项见于「主轴承噪声」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p14:e3.  
- **involves_component**: 表1-1的原因项「飞轮或变矩器太松」所指的部件包括变矩器（该原因项见于「主轴承噪声」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p14:e3.  
- **involves_component**: 表1-1的原因项「主轴承盖太松」所指的部件包括主轴承盖（该原因项见于「主轴承噪声」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p14:e3.  
- **involves_component**: 表1-1的原因项「曲轴安装不当」所指的部件包括曲轴（该原因项见于「主轴承噪声」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p14:e3.  
- **involves_component**: 表1-1的原因项「连杆错位」所指的部件包括连杆（该原因项见于 2 个现象行，第一个是「连杆轴承响」）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p14:e4, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p15:e1.  
- **involves_component**: 表1-1的原因项「连杆螺母未按规定力矩拧紧」所指的部件包括连杆螺母（该原因项见于「连杆轴承响」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p14:e4.  
- **involves_component**: 表1-1的原因项「轴瓦不对或轴瓦错位」所指的部件包括轴瓦（该原因项见于「连杆轴承响」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p14:e4.  
- **involves_component**: 表1-1的原因项「正时链条磨损」所指的部件包括正时链条（该原因项见于「正时链条和链轮噪声」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p14:e5.  
- **involves_component**: 表1-1的原因项「链轮损坏」所指的部件包括链轮（该原因项见于「正时链条和链轮噪声」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p14:e5.  
- **involves_component**: 表1-1的原因项「凸轮轴或曲轴上的链轮太松」所指的部件包括链轮（该原因项见于「正时链条和链轮噪声」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p14:e5.  
- **involves_component**: 表1-1的原因项「凸轮轴或曲轴端隙太大」所指的部件包括凸轮轴（该原因项见于「正时链条和链轮噪声」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p14:e5.  
- **involves_component**: 表1-1的原因项「凸轮轴或曲轴端隙太大」所指的部件包括曲轴（该原因项见于「正时链条和链轮噪声」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p14:e5.  
- **involves_component**: 表1-1的原因项「活塞销磨损或太松」所指的部件包括活塞销（该原因项见于「活塞噪声」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p15:e1.  
- **involves_component**: 表1-1的原因项「活塞销装配不当」所指的部件包括活塞销（该原因项见于「活塞噪声」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p15:e1.  
- **involves_component**: 表1-1的原因项「活塞与缸孔的间隙太大」所指的部件包括活塞（该原因项见于「活塞噪声」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p15:e1.  
- **involves_component**: 表1-1的原因项「活塞与缸孔的间隙太大」所指的部件包括缸孔（该原因项见于「活塞噪声」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p15:e1.  
- **involves_component**: 表1-1的原因项「活塞顶部积炭撞击气缸盖」所指的部件包括活塞（该原因项见于「活塞噪声」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p15:e1.  
- **involves_component**: 表1-1的原因项「活塞顶部积炭撞击气缸盖」所指的部件包括气缸盖（该原因项见于「活塞噪声」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p15:e1.  
- **involves_component**: 表1-1的原因项「活塞环槽磨损或折断」所指的部件包括活塞环槽（该原因项见于「活塞噪声」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p15:e1.  
- **involves_component**: 表1-1的原因项「活塞断裂」所指的部件包括活塞（该原因项见于「活塞噪声」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p15:e1.  
- **involves_component**: 表1-1的原因项「活塞环磨损或折断」所指的部件包括活塞环（该原因项见于「活塞噪声」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p15:e1.  
- **involves_component**: 表1-1的原因项「活塞环端隙不足」所指的部件包括活塞环（该原因项见于「活塞噪声」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p15:e1.  
- **involves_component**: 表1-1的原因项「活塞错位180°」所指的部件包括活塞（该原因项见于「活塞噪声」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p15:e1.  
- **involves_component**: 表1-1的原因项「活塞裙部形状不正确」所指的部件包括活塞裙部（该原因项见于「活塞噪声」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p15:e1.  
- **involves_component**: 表1-1的原因项「气门弹簧折断或弹力不足」所指的部件包括气门弹簧（该原因项见于「气门噪声」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p15:e2.  
- **involves_component**: 表1-1的原因项「气门粘结或翘曲」所指的部件包括气门（该原因项见于「气门噪声」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p15:e2.  
- **involves_component**: 表1-1的原因项「凸轮轴凸圆损坏或加工不良」所指的部件包括凸轮轴（该原因项见于「气门噪声」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p15:e2.  
- **involves_component**: 表1-1的原因项「气门润滑不良、油压过低」所指的部件包括气门（该原因项见于「气门噪声」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p15:e2.  
- **involves_component**: 表1-1的原因项「气门与气门导管之间间隙太大」所指的部件包括气门（该原因项见于「气门噪声」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p15:e2.  
- **involves_component**: 表1-1的原因项「气门与气门导管之间间隙太大」所指的部件包括气门导管（该原因项见于「气门噪声」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p15:e2.  
- **involves_component**: 表1-1的原因项「气门导管磨损」所指的部件包括气门导管（该原因项见于「气门噪声」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p15:e2.  
- **involves_component**: 表1-1的原因项「气门摇臂磨损」所指的部件包括气门摇臂（该原因项见于「气门噪声」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p15:e2.  
- **involves_component**: 表1-1的原因项「气门摇臂螺栓折断」所指的部件包括气门摇臂螺栓（该原因项见于「气门噪声」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p15:e2.  
- **involves_component**: 表1-1的原因项「气门摇臂附件太松或磨损」所指的部件包括气门摇臂附件（该原因项见于「气门噪声」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p15:e2.  
- **involves_component**: 表1-1的原因项「气门导管磨损或错位」所指的部件包括气门导管（该原因项见于「气门噪声」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p15:e2.  
- **involves_component**: 表1-1的原因项「冷却水道堵塞」所指的部件包括冷却水道（该原因项见于「发动机过热」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p15:e3.  
- **involves_component**: 表1-1的原因项「冷却液水泵有故障或传动带打滑」所指的部件包括冷却液水泵（该原因项见于「发动机过热」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p15:e3.  
- **involves_component**: 表1-1的原因项「冷却液水泵有故障或传动带打滑」所指的部件包括传动带（该原因项见于「发动机过热」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p15:e3.  
- **involves_component**: 表1-1的原因项「节温器不能有效打开」所指的部件包括节温器（该原因项见于「发动机过热」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p15:e3.  
- **involves_component**: 表1-1的原因项「散热器片被脏物堵塞」所指的部件包括散热器片（该原因项见于「发动机过热」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p15:e3.  
- **involves_component**: 表1-1的原因项「冷却风扇故障或其他控制电路故障」所指的部件包括冷却风扇（该原因项见于「发动机过热」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p15:e3.  
- **involves_component**: 表1-1的原因项「散热器盖限压阀损坏」所指的部件包括散热器盖（该原因项见于「冷却液泄漏」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p16:e1.  
- **involves_component**: 表1-1的原因项「冷却液回水壶软管泄漏」所指的部件包括冷却液回水壶软管（该原因项见于「冷却液泄漏」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p16:e1.  
- **involves_component**: 表1-1的原因项「冷却系统各软管因老化而泄漏，或管接头松脱、密封不良」所指的部件包括冷却系统软管（该原因项见于「冷却液泄漏」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p16:e1.  
- **involves_component**: 表1-1的原因项「冷却系统各软管因老化而泄漏，或管接头松脱、密封不良」所指的部件包括管接头（该原因项见于「冷却液泄漏」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p16:e1.  
- **involves_component**: 表1-1的原因项「水泵衬垫泄漏或水泵水封失效」所指的部件包括水泵衬垫（该原因项见于「冷却液泄漏」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p16:e1.  
- **involves_component**: 表1-1的原因项「水泵衬垫泄漏或水泵水封失效」所指的部件包括水泵水封（该原因项见于「冷却液泄漏」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p16:e1.  
- **involves_component**: 表1-1的原因项「散热器损坏，或缸体与缸盖有裂纹、气缸盖密封垫损坏」所指的部件包括散热器（该原因项见于「冷却液泄漏」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p16:e1.  
- **involves_component**: 表1-1的原因项「散热器损坏，或缸体与缸盖有裂纹、气缸盖密封垫损坏」所指的部件包括缸体（该原因项见于「冷却液泄漏」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p16:e1.  
- **involves_component**: 表1-1的原因项「散热器损坏，或缸体与缸盖有裂纹、气缸盖密封垫损坏」所指的部件包括缸盖（该原因项见于「冷却液泄漏」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p16:e1.  
- **involves_component**: 表1-1的原因项「散热器损坏，或缸体与缸盖有裂纹、气缸盖密封垫损坏」所指的部件包括气缸盖密封垫（该原因项见于「冷却液泄漏」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p16:e1.  
- **involves_component**: 表1-1的原因项「冷却液排放螺栓、排气螺钉、加热器等出现泄漏」所指的部件包括冷却液排放螺栓（该原因项见于「冷却液泄漏」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p16:e1.  
- **involves_component**: 表1-1的原因项「冷却液排放螺栓、排气螺钉、加热器等出现泄漏」所指的部件包括冷却液排气螺钉（该原因项见于「冷却液泄漏」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p16:e1.  
- **involves_component**: 表1-1的原因项「冷却液排放螺栓、排气螺钉、加热器等出现泄漏」所指的部件包括加热器（该原因项见于「冷却液泄漏」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p16:e1.  
- **involves_component**: 表1-1的原因项「曲轴箱通风系统失效」所指的部件包括曲轴箱通风系统（该原因项见于「机油消耗过多」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p16:e2.  
- **involves_component**: 表1-1的原因项「活塞、活塞环过度磨损或安装不当」所指的部件包括活塞（该原因项见于「机油消耗过多」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p16:e2.  
- **involves_component**: 表1-1的原因项「活塞、活塞环过度磨损或安装不当」所指的部件包括活塞环（该原因项见于「机油消耗过多」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p16:e2.  
- **involves_component**: 表1-1的原因项「气门油封失效，或气门杆与导管过度磨损致间隙过大」所指的部件包括气门油封（该原因项见于「机油消耗过多」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p16:e2.  
- **involves_component**: 表1-1的原因项「气门油封失效，或气门杆与导管过度磨损致间隙过大」所指的部件包括气门杆（该原因项见于「机油消耗过多」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p16:e2.  
- **involves_component**: 表1-1的原因项「气门油封失效，或气门杆与导管过度磨损致间隙过大」所指的部件包括气门导管（该原因项见于「机油消耗过多」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p16:e2.  
- **involves_component**: 表1-1的原因项「集滤器滤网堵塞」所指的部件包括集滤器滤网（该原因项见于「机油压力过低或无压力」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p16:e3.  
- **involves_component**: 表1-1的原因项「机油滤清器堵塞」所指的部件包括机油滤清器（该原因项见于「机油压力过低或无压力」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p16:e3.  
- **involves_component**: 表1-1的原因项「吸油管有裂纹或孔洞」所指的部件包括吸油管（该原因项见于「机油压力过低或无压力」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p16:e3.  
- **involves_component**: 表1-1的原因项「机油泵过度磨损或齿轮损坏」所指的部件包括机油泵（该原因项见于「机油压力过低或无压力」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p16:e3.  
- **involves_component**: 表1-1的原因项「机油道开裂或堵塞」所指的部件包括机油道（该原因项见于「机油压力过低或无压力」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p16:e3.  
- **involves_component**: 表1-1的原因项「机油道堵塞」所指的部件包括机油道（该原因项见于「机油压力过低或无压力」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p16:e3.  
- **involves_component**: 表1-1的原因项「压力调节阀卡滞」所指的部件包括压力调节阀（该原因项见于「机油压力过低或无压力」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p16:e3.  
- **involves_component**: 表1-1的原因项「曲轴主轴承或连杆轴承严重磨损」所指的部件包括曲轴主轴承（该原因项见于「机油压力过低或无压力」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p16:e3.  
- **involves_component**: 表1-1的原因项「曲轴主轴承或连杆轴承严重磨损」所指的部件包括连杆轴承（该原因项见于「机油压力过低或无压力」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p16:e3.  
- **involves_component**: 表1-1的原因项「凸轮轴过度磨损或机加工不良」所指的部件包括凸轮轴（该原因项见于「机油压力过低或无压力」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p16:e3.  
- **involves_component**: 表1-1的原因项「点火线圈及其线路故障」所指的部件包括点火线圈（该原因项见于 6 个现象行，第一个是「发动机不能起动或起动困难」）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p16:e4, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p17:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p17:e2, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p18:e2, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e2, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p23:e2.  
- **involves_component**: 表1-1的原因项「火花塞不正常」所指的部件包括火花塞（该原因项见于「发动机不能起动或起动困难」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p16:e4.  
- **involves_component**: 表1-1的原因项「CKP（曲轴位置）或 CMP（凸轮轴位置）传感器及其线路故障」所指的部件包括曲轴位置（CKP）传感器（该原因项见于 12 个现象行，第一个是「发动机不能起动或起动困难」）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p16:e4, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p17:e2, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p18:e2, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p18:e3, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p19:e3, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e2, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p21:e2, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p22:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p22:e4, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p23:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p23:e2.  
- **involves_component**: 表1-1的原因项「CKP（曲轴位置）或 CMP（凸轮轴位置）传感器及其线路故障」所指的部件包括凸轮轴位置（CMP）传感器（该原因项见于 12 个现象行，第一个是「发动机不能起动或起动困难」）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p16:e4, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p17:e2, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p18:e2, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p18:e3, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p19:e3, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e2, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p21:e2, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p22:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p22:e4, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p23:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p23:e2.  
- **involves_component**: 表1-1的原因项「ECM/PCM 及其相关电路故障」所指的部件包括ECM/PCM（该原因项见于 15 个现象行，第一个是「发动机不能起动或起动困难」）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p16:e4, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p17:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p17:e2, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p18:e2, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p19:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p19:e2, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p19:e3, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e3, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p21:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p21:e2, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p22:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p22:e2, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p22:e3, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p22:e4, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p23:e1.  
- **involves_component**: 表1-1的原因项「燃油泵及燃油泵控制电路故障」所指的部件包括燃油泵（该原因项见于 2 个现象行，第一个是「发动机不能起动或起动困难」）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p16:e4, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p18:e2.  
- **involves_component**: 表1-1的原因项「燃油泵及燃油泵控制电路故障」所指的部件包括燃油泵控制电路（该原因项见于 2 个现象行，第一个是「发动机不能起动或起动困难」）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p16:e4, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p18:e2.  
- **involves_component**: 表1-1的原因项「喷油器堵塞或损坏」所指的部件包括喷油器（该原因项见于 3 个现象行，第一个是「发动机不能起动或起动困难」）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p16:e4, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p22:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p22:e2.  
- **involves_component**: 表1-1的原因项「发动机冷却液温度（ECT）传感器及其线路故障」所指的部件包括发动机冷却液温度（ECT）传感器（该原因项见于 14 个现象行，第一个是「发动机不能起动或起动困难」）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p16:e4, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p17:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p18:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p19:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e2, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e3, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p21:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p21:e2, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p22:e2, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p22:e3, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p22:e4, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p23:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p23:e2.  
- **involves_component**: 表1-1的原因项「怠速控制系统故障」所指的部件包括怠速控制系统（该原因项见于 8 个现象行，第一个是「发动机不能起动或起动困难」）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p16:e4, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p19:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e2, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p21:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p21:e2, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p22:e2, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p22:e4, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p23:e2.  
- **involves_component**: 表1-1的原因项「EGR 系统连接、密封或动作不正常」所指的部件包括EGR 系统（该原因项见于「发动机不能起动或起动困难」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p16:e4.  
- **involves_component**: 表1-1的原因项「活塞、缸盖、气门组件、凸轮轴或正时的安装不正确」所指的部件包括活塞（该原因项见于「发动机不能起动或起动困难」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p16:e4.  
- **involves_component**: 表1-1的原因项「活塞、缸盖、气门组件、凸轮轴或正时的安装不正确」所指的部件包括缸盖（该原因项见于「发动机不能起动或起动困难」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p16:e4.  
- **involves_component**: 表1-1的原因项「活塞、缸盖、气门组件、凸轮轴或正时的安装不正确」所指的部件包括气门组件（该原因项见于「发动机不能起动或起动困难」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p16:e4.  
- **involves_component**: 表1-1的原因项「活塞、缸盖、气门组件、凸轮轴或正时的安装不正确」所指的部件包括凸轮轴（该原因项见于「发动机不能起动或起动困难」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p16:e4.  
- **involves_component**: 表1-1的原因项「火花塞损坏或型号不对」所指的部件包括火花塞（该原因项见于 3 个现象行，第一个是「动力不稳（功率波动）」）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p17:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p17:e2, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p18:e2.  
- **involves_component**: 表1-1的原因项「点火系统相关控制线路故障」所指的部件包括点火系统相关控制线路（该原因项见于「动力不稳（功率波动）」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p17:e1.  
- **involves_component**: 表1-1的原因项「燃油泵滤网堵塞」所指的部件包括燃油泵滤网（该原因项见于 8 个现象行，第一个是「动力不稳（功率波动）」）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p17:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p19:e3, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e2, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e3, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p21:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p21:e2, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p23:e1.  
- **involves_component**: 表1-1的原因项「喷油器故障或其线路连接不正常」所指的部件包括喷油器（该原因项见于「动力不稳（功率波动）」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p17:e1.  
- **involves_component**: 表1-1的原因项「燃油泵故障」所指的部件包括燃油泵（该原因项见于 7 个现象行，第一个是「动力不稳（功率波动）」）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p17:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p19:e3, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e3, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p21:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p22:e3, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p23:e1.  
- **involves_component**: 表1-1的原因项「MAF（空气质量流量）或 IAT（进气温度）传感器及其线路故障」所指的部件包括空气质量流量（MAF）传感器（该原因项见于 5 个现象行，第一个是「动力不稳（功率波动）」）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p17:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p17:e2, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e2, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e3, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p21:e1.  
- **involves_component**: 表1-1的原因项「MAF（空气质量流量）或 IAT（进气温度）传感器及其线路故障」所指的部件包括进气温度（IAT）传感器（该原因项见于 5 个现象行，第一个是「动力不稳（功率波动）」）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p17:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p17:e2, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e2, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e3, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p21:e1.  
- **involves_component**: 表1-1的原因项「副热氧传感器（副HO2S（S2））与空燃比（A/F）传感器及其线路故障」所指的部件包括空燃比（A/F）传感器（该原因项见于 4 个现象行，第一个是「动力不稳（功率波动）」）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p17:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p17:e2, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p21:e2, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p23:e1.  
- **involves_component**: 表1-1的原因项「副热氧传感器（副HO2S（S2））与空燃比（A/F）传感器及其线路故障」所指的部件包括副热氧传感器（副HO2S（S2））（该原因项见于 4 个现象行，第一个是「动力不稳（功率波动）」）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p17:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p17:e2, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p21:e2, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p23:e1.  
- **involves_component**: 表1-1的原因项「空气滤清器堵塞」所指的部件包括空气滤清器（该原因项见于 6 个现象行，第一个是「动力不稳（功率波动）」）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p17:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e2, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e3, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p21:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p23:e2.  
- **involves_component**: 表1-1的原因项「EGR 系统及其线路故障」所指的部件包括EGR 系统（该原因项见于 3 个现象行，第一个是「动力不稳（功率波动）」）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p17:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p21:e2, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p22:e3.  
- **involves_component**: 表1-1的原因项「排气管、消声器或三元催化转化器发生堵塞或损坏」所指的部件包括排气管（该原因项见于「动力不稳（功率波动）」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p17:e1.  
- **involves_component**: 表1-1的原因项「排气管、消声器或三元催化转化器发生堵塞或损坏」所指的部件包括消声器（该原因项见于「动力不稳（功率波动）」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p17:e1.  
- **involves_component**: 表1-1的原因项「排气管、消声器或三元催化转化器发生堵塞或损坏」所指的部件包括三元催化转化器（该原因项见于「动力不稳（功率波动）」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p17:e1.  
- **involves_component**: 表1-1的原因项「变速器、变矩器故障」所指的部件包括变速器（该原因项见于「动力不稳（功率波动）」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p17:e1.  
- **involves_component**: 表1-1的原因项「变速器、变矩器故障」所指的部件包括变矩器（该原因项见于「动力不稳（功率波动）」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p17:e1.  
- **involves_component**: 表1-1的原因项「喷油器堵塞、发卡或损坏」所指的部件包括喷油器（该原因项见于 2 个现象行，第一个是「功率不足，加速不良」）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p17:e2, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p18:e2.  
- **involves_component**: 表1-1的原因项「节气门体过脏或损坏」所指的部件包括节气门体（该原因项见于 2 个现象行，第一个是「功率不足，加速不良」）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p17:e2, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p23:e1.  
- **involves_component**: 表1-1的原因项「EGR 阀系统故障」所指的部件包括EGR 阀（该原因项见于「功率不足，加速不良」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p17:e2.  
- **involves_component**: 表1-1的原因项「爆燃传感器及其线路故障」所指的部件包括爆燃传感器（该原因项见于 6 个现象行，第一个是「功率不足，加速不良」）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p17:e2, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p18:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p19:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p22:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p22:e4, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p23:e2.  
- **involves_component**: 表1-1的原因项「活塞与缸孔磨损过度」所指的部件包括活塞（该原因项见于「功率不足，加速不良」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p17:e2.  
- **involves_component**: 表1-1的原因项「活塞与缸孔磨损过度」所指的部件包括缸孔（该原因项见于「功率不足，加速不良」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p17:e2.  
- **involves_component**: 表1-1的原因项「排气管、三元催化转化器堵塞」所指的部件包括排气管（该原因项见于「功率不足，加速不良」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p17:e2.  
- **involves_component**: 表1-1的原因项「排气管、三元催化转化器堵塞」所指的部件包括三元催化转化器（该原因项见于「功率不足，加速不良」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p17:e2.  
- **involves_component**: 表1-1的原因项「变矩器及变速器内部不正常」所指的部件包括变矩器（该原因项见于「功率不足，加速不良」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p17:e2.  
- **involves_component**: 表1-1的原因项「变矩器及变速器内部不正常」所指的部件包括变速器（该原因项见于「功率不足，加速不良」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p17:e2.  
- **involves_component**: 表1-1的原因项「EGR 系统故障（流量不正常）」所指的部件包括EGR 系统（该原因项见于「发动机爆燃」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p18:e1.  
- **involves_component**: 表1-1的原因项「电子风扇或其控制线路故障」所指的部件包括电子风扇（该原因项见于「发动机爆燃」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p18:e1.  
- **involves_component**: 表1-1的原因项「燃烧室有积炭，或气门密封面处有机油泄漏」所指的部件包括燃烧室（该原因项见于「发动机爆燃」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p18:e1.  
- **involves_component**: 表1-1的原因项「燃烧室有积炭，或气门密封面处有机油泄漏」所指的部件包括气门密封面（该原因项见于「发动机爆燃」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p18:e1.  
- **involves_component**: 表1-1的原因项「活塞、缸盖、凸轮轴安装不正确」所指的部件包括活塞（该原因项见于「发动机爆燃」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p18:e1.  
- **involves_component**: 表1-1的原因项「活塞、缸盖、凸轮轴安装不正确」所指的部件包括缸盖（该原因项见于「发动机爆燃」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p18:e1.  
- **involves_component**: 表1-1的原因项「活塞、缸盖、凸轮轴安装不正确」所指的部件包括凸轮轴（该原因项见于「发动机爆燃」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p18:e1.  
- **involves_component**: 表1-1的原因项「变矩器及自动变速器故障」所指的部件包括变矩器（该原因项见于「发动机爆燃」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p18:e1.  
- **involves_component**: 表1-1的原因项「变矩器及自动变速器故障」所指的部件包括自动变速器（该原因项见于「发动机爆燃」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p18:e1.  
- **involves_component**: 表1-1的原因项「燃油管路堵塞或泄漏」所指的部件包括燃油管路（该原因项见于「发动机缺火」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p18:e2.  
- **involves_component**: 表1-1的原因项「气门关闭不严」所指的部件包括气门（该原因项见于 4 个现象行，第一个是「发动机缺火」）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p18:e2, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p19:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p21:e2, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p23:e1.  
- **involves_component**: 表1-1的原因项「进气歧管发生泄漏」所指的部件包括进气歧管（该原因项见于 3 个现象行，第一个是「发动机缺火」）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p18:e2, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p19:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p21:e2.  
- **involves_component**: 表1-1的原因项「气缸磨损过度」所指的部件包括气缸（该原因项见于 3 个现象行，第一个是「发动机缺火」）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p18:e2, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p19:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p21:e2.  
- **involves_component**: 表1-1的原因项「喷油器或火花塞密封不严」所指的部件包括喷油器（该原因项见于 4 个现象行，第一个是「发动机缺火」）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p18:e2, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p19:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p21:e2, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p23:e1.  
- **involves_component**: 表1-1的原因项「喷油器或火花塞密封不严」所指的部件包括火花塞（该原因项见于 4 个现象行，第一个是「发动机缺火」）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p18:e2, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p19:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p21:e2, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p23:e1.  
- **involves_component**: 表1-1的原因项「点火线圈工作性能不稳定」所指的部件包括点火线圈（该原因项见于 5 个现象行，第一个是「发动机经济性差，油耗高」）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p18:e3, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e3, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p21:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p21:e2, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p22:e4.  
- **involves_component**: 表1-1的原因项「火花塞间隙不对或损坏」所指的部件包括火花塞（该原因项见于 3 个现象行，第一个是「发动机经济性差，油耗高」）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p18:e3, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p22:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p22:e4.  
- **involves_component**: 表1-1的原因项「进气歧管绝对压力（MAP）传感器或其线路故障」所指的部件包括进气歧管绝对压力（MAP）传感器（该原因项见于 6 个现象行，第一个是「发动机经济性差，油耗高」）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p19:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p19:e3, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p21:e2, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p22:e3, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p22:e4, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p23:e1.  
- **involves_component**: 表1-1的原因项「燃油压力调节器故障」所指的部件包括燃油压力调节器（该原因项见于 11 个现象行，第一个是「发动机经济性差，油耗高」）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p19:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p19:e3, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e2, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e3, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p21:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p21:e2, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p22:e3, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p22:e4, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p23:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p23:e2.  
- **involves_component**: 表1-1的原因项「喷油器泄漏或雾化不正常」所指的部件包括喷油器（该原因项见于「发动机经济性差，油耗高」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p19:e1.  
- **involves_component**: 表1-1的原因项「燃油管泄漏」所指的部件包括燃油管（该原因项见于「发动机经济性差，油耗高」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p19:e1.  
- **involves_component**: 表1-1的原因项「进气温度（IAT）传感器故障」所指的部件包括进气温度（IAT）传感器（该原因项见于 3 个现象行，第一个是「发动机经济性差，油耗高」）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p19:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p22:e4, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p23:e1.  
- **involves_component**: 表1-1的原因项「节气门位置传感器及其线路故障」所指的部件包括节气门位置传感器（该原因项见于 5 个现象行，第一个是「发动机经济性差，油耗高」）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p19:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p21:e2, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p22:e2, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p22:e4, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p23:e1.  
- **involves_component**: 表1-1的原因项「蓄电池电压故障」所指的部件包括蓄电池（该原因项见于「发动机转不动」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p19:e2.  
- **involves_component**: 表1-1的原因项「点火开关及其相关电路故障」所指的部件包括点火开关（该原因项见于「发动机转不动」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p19:e2.  
- **involves_component**: 表1-1的原因项「起动机、继电器及其相关电路故障」所指的部件包括起动机（该原因项见于「发动机转不动」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p19:e2.  
- **involves_component**: 表1-1的原因项「起动机、继电器及其相关电路故障」所指的部件包括继电器（该原因项见于「发动机转不动」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p19:e2.  
- **involves_component**: 表1-1的原因项「蓄电池故障」所指的部件包括蓄电池（该原因项见于「发动机能转动但初期不能燃烧」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p19:e3.  
- **involves_component**: 表1-1的原因项「起动开关及其相关电路故障」所指的部件包括起动开关（该原因项见于「发动机能转动但初期不能燃烧」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p19:e3.  
- **involves_component**: 表1-1的原因项「点火线圈损坏或其相关电路故障」所指的部件包括点火线圈（该原因项见于 2 个现象行，第一个是「发动机能转动但初期不能燃烧」）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p19:e3, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e1.  
- **involves_component**: 表1-1的原因项「火花塞故障」所指的部件包括火花塞（该原因项见于 6 个现象行，第一个是「发动机能转动但初期不能燃烧」）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p19:e3, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e2, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e3, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p21:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p21:e2.  
- **involves_component**: 表1-1的原因项「各连接软管泄漏或损坏」所指的部件包括连接软管（该原因项见于「发动机能转动但初期不能燃烧」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p19:e3.  
- **involves_component**: 表1-1的原因项「怠速控制系统及其相关电路故障」所指的部件包括怠速控制系统（该原因项见于 2 个现象行，第一个是「发动机能转动但初期不能燃烧」）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p19:e3, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e1.  
- **involves_component**: 表1-1的原因项「主继电器及其相关电路故障」所指的部件包括主继电器（该原因项见于「发动机能转动但初期不能燃烧」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p19:e3.  
- **involves_component**: 表1-1的原因项「油管泄漏或变形」所指的部件包括油管（该原因项见于「发动机能转动但初期不能燃烧」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p19:e3.  
- **involves_component**: 表1-1的原因项「喷油器损坏或堵塞」所指的部件包括喷油器（该原因项见于「发动机能转动但初期不能燃烧」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p19:e3.  
- **involves_component**: 表1-1的原因项「气缸过度磨损」所指的部件包括气缸（该原因项见于 3 个现象行，第一个是「发动机能转动但初期不能燃烧」）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p19:e3, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e2.  
- **involves_component**: 表1-1的原因项「配气机构密封不严」所指的部件包括配气机构（该原因项见于 3 个现象行，第一个是「发动机能转动但初期不能燃烧」）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p19:e3, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e2.  
- **involves_component**: 表1-1的原因项「气缸盖或气缸缸体变形」所指的部件包括气缸盖（该原因项见于 3 个现象行，第一个是「发动机能转动但初期不能燃烧」）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p19:e3, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e2.  
- **involves_component**: 表1-1的原因项「气缸盖或气缸缸体变形」所指的部件包括气缸缸体（该原因项见于 3 个现象行，第一个是「发动机能转动但初期不能燃烧」）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p19:e3, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e2.  
- **involves_component**: 表1-1的原因项「真空软管泄漏」所指的部件包括真空软管（该原因项见于「燃烧不完全」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e1.  
- **involves_component**: 表1-1的原因项「喷油器及其线路故障」所指的部件包括喷油器（该原因项见于「燃烧不完全」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e1.  
- **involves_component**: 表1-1的原因项「气缸垫密封不严」所指的部件包括气缸垫（该原因项见于「燃烧不完全」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e1.  
- **involves_component**: 表1-1的原因项「喷油器堵塞或雾化不良」所指的部件包括喷油器（该原因项见于 2 个现象行，第一个是「常温起动困难」）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e2, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p21:e1.  
- **involves_component**: 表1-1的原因项「气缸垫密封损坏」所指的部件包括气缸垫（该原因项见于「常温起动困难」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e2.  
- **involves_component**: 表1-1的原因项「喷油器故障」所指的部件包括喷油器（该原因项见于「冷起动困难」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p20:e3.  
- **involves_component**: 表1-1的原因项「真空管路泄漏」所指的部件包括真空管路（该原因项见于「热起动困难」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p21:e1.  
- **involves_component**: 表1-1的原因项「喷油器损坏或雾化不良」所指的部件包括喷油器（该原因项见于「怠速不稳」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p21:e2.  
- **involves_component**: 表1-1的原因项「进气温度（IAT）传感器及其线路故障」所指的部件包括进气温度（IAT）传感器（该原因项见于 3 个现象行，第一个是「怠速不稳」）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p21:e2, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p22:e2, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p23:e2.  
- **involves_component**: 表1-1的原因项「曲轴箱强制通风（PCV）系统及其控制线路故障」所指的部件包括曲轴箱强制通风（PCV）系统（该原因项见于「怠速不稳」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p21:e2.  
- **involves_component**: 表1-1的原因项「燃烧室内积炭严重」所指的部件包括燃烧室（该原因项见于「发动机爆燃」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p22:e1.  
- **involves_component**: 表1-1的原因项「加速踏板位置（APP）传感器故障，或是节气门拉索的调整不当」所指的部件包括加速踏板位置（APP）传感器（该原因项见于「怠速转速太高」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p22:e2.  
- **involves_component**: 表1-1的原因项「加速踏板位置（APP）传感器故障，或是节气门拉索的调整不当」所指的部件包括节气门拉索（该原因项见于「怠速转速太高」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p22:e2.  
- **involves_component**: 表1-1的原因项「VTEC 装置故障」所指的部件包括VTEC 装置（该原因项见于「怠速转速太高」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p22:e2.  
- **involves_component**: 表1-1的原因项「空调（A/C）压缩机离合器继电器故障，或空调（A/C）开关故障」所指的部件包括空调（A/C）压缩机离合器继电器（该原因项见于「怠速转速太高」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p22:e2.  
- **involves_component**: 表1-1的原因项「空调（A/C）压缩机离合器继电器故障，或空调（A/C）开关故障」所指的部件包括空调（A/C）开关（该原因项见于「怠速转速太高」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p22:e2.  
- **involves_component**: 表1-1的原因项「燃油蒸发排放（EVAP）控制系统故障」所指的部件包括燃油蒸发排放（EVAP）控制系统（该原因项见于「怠速转速太高」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p22:e2.  
- **involves_component**: 表1-1的原因项「进气软管泄漏」所指的部件包括进气软管（该原因项见于「怠速转速太低」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p22:e3.  
- **involves_component**: 表1-1的原因项「喷油器堵塞或工作不良」所指的部件包括喷油器（该原因项见于「怠速转速太低」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p22:e3.  
- **involves_component**: 表1-1的原因项「喷油器不工作或损坏」所指的部件包括喷油器（该原因项见于「排气管“放炮”」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p22:e4.  
- **involves_component**: 表1-1的原因项「喷油器损坏或其相关线路故障」所指的部件包括喷油器（该原因项见于「发动机回火」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p23:e1.  
- **involves_component**: 表1-1的原因项「燃油管路泄漏」所指的部件包括燃油管路（该原因项见于「发动机回火」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p23:e1.  
- **involves_component**: 表1-1的原因项「离合器打滑」所指的部件包括离合器（该原因项见于「加速时发抖」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p23:e2.  
- **involves_component**: 表1-1的原因项「变速器轴松旷、制动器拖滞」所指的部件包括变速器轴（该原因项见于「加速时发抖」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p23:e2.  
- **involves_component**: 表1-1的原因项「变速器轴松旷、制动器拖滞」所指的部件包括制动器（该原因项见于「加速时发抖」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p23:e2.  
- **involves_component**: 表1-1的原因项「燃油泵损坏」所指的部件包括燃油泵（该原因项见于「加速时发抖」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p23:e2.  
- **involves_component**: 表1-1的原因项「喷油器堵塞」所指的部件包括喷油器（该原因项见于「加速时发抖」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p23:e2.  
- **involves_component**: 表1-1的原因项「节气门位置传感器故障」所指的部件包括节气门位置传感器（该原因项见于「加速时发抖」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p23:e2.  
- **involves_component**: 表1-1的原因项「火花塞损坏、型号不对或间隙过大或过小」所指的部件包括火花塞（该原因项见于「加速时发抖」行）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p23:e2.  
- **describes_condition**: 书中概称：ECM/PCM 比较可靠，不容易出故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p23:e3.  
- **describes_condition**: 正常使用时，ECM/PCM 的故障率不高于千分之一。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p23:e3.  
- **describes_condition**: 不过，发动机工作时间一长，ECM/PCM 的故障率就会明显上升。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p23:e3.  
- **fails_as**: 书中列出的 ECM/PCM 故障原因之一：焊点松脱。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p24:e1.  
- **fails_as**: 书中列出的 ECM/PCM 故障原因之一：电容元件失效。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p24:e1.  
- **fails_as**: 书中列出的 ECM/PCM 故障原因之一：集成块损坏。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p24:e1.  
- **fails_as**: 书中列出的 ECM/PCM 故障原因之一：电控单元固定脚螺栓松动。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p24:e1.  
- **fails_as**: 书中列出的 ECM/PCM 故障原因之一：电子元件损坏。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p24:e1.  
- **presents_as**: 书中称：ECM/PCM 一旦出故障，会造成发动机不能起动或难以起动。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p24:e1.  
- **presents_as**: 书中把“无高速”列为 ECM/PCM 出故障后会造成的表现之一。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p24:e1.  
- **presents_as**: 书中把“耗油量大”列为 ECM/PCM 出故障后会造成的表现之一。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p24:e1.  
- **repair_recommendation**: 对于 ECM/PCM 故障，书中的处置意见是：一般应更换总成。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p24:e1.  
- **performs_function**: 传感器主要是把发动机工况信息提供给 ECM/PCM。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p24:e1.  
- **failure_effect**: 传感器一般一出故障，就会直接影响 ECU 取得准确信息的来源。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p24:e1.  
- **failure_effect**: 进而对发动机造成失控或控制不正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p24:e1.  
- **describes_condition**: 书中称传感器在电控汽油喷射系统中比较容易出故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p24:e1.  
- **fails_as**: 书中列出的传感器故障原因之一：弹性元器件失效。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p24:e1.  
- **fails_as**: 书中列出的传感器故障原因之一：真空膜片破损。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p24:e1.  
- **fails_as**: 书中列出的传感器故障原因之一：接触部位磨损或烧蚀。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p24:e1.  
- **fails_as**: 书中列出的传感器故障原因之一：外围线路故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p24:e1.  
- **presents_as**: 接插件出故障时，发动机工作不稳定，时好时坏。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p24:e1.  
- **diagnosed_by**: 书中称，接插件故障一般可以用故障征兆模拟试验法来诊断。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p24:e1.  
- **fails_as**: 书中列出的接插件故障原因之一：接插件老化失效。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p24:e1.  
- **fails_as**: 书中列出的接插件故障原因之一：接头松动。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p24:e1.  
- **fails_as**: 书中列出的接插件故障原因之一：接头接触不良。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p24:e1.  
- **presents_as**: 喷油器故障主要会造成发动机某一缸不工作或工作不良。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p24:e1.  
- **describes_threshold**: 书中对“相差太大”加注的尺度是 15 s 超过 8～10 mL。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p24:e1.  
- **presents_as**: 各缸喷油器喷油量相差太大时，也会造成整个发动机工作不稳定等故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p24:e1.  
- **fails_as**: 书中列出的喷油器故障表现之一：电磁线圈工作不良。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p24:e1.  
- **fails_as**: 书中列出的喷油器故障表现之一：喷油器卡死。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p24:e1.  
- **fails_as**: 书中列出的喷油器故障表现之一：堵塞。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p24:e1.  
- **fails_as**: 书中列出的喷油器故障表现之一：泄漏。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p24:e1.  
- **fails_as**: 书中列出的喷油器故障表现之一：雾化状况不好。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p24:e1.  
- **fails_as**: 书中列出的喷油器故障表现之一：相关电路出现断路、短路或接触不良。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p24:e1.  
- **describes_condition**: 电控汽油喷射系统里有大量的真空管及其他管道，它们大多是橡胶制品。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p24:e1.  
- **describes_condition**: 由于多是橡胶制品，受热、沾油，时间一长就会老化。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p24:e1.  
- **fails_as**: 书中列出的真空软管及其他管道的故障表现之一：胶管老化。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p24:e1.  
- **fails_as**: 书中列出的真空软管及其他管道的故障表现之一：管口破裂。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p24:e1.  
- **fails_as**: 书中列出的真空软管及其他管道的故障表现之一：卡子未卡紧。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p24:e1.  
- **fails_as**: 书中列出的真空软管及其他管道的故障表现之一：接口松动。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p24:e1.  
- **performs_function**: 燃油压力调节器用来调节燃油管路中的压力。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p24:e1.  
- **failure_effect**: 燃油压力调节器出故障时，会明显影响发动机的供油量。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p24:e1.  
- **presents_as**: 书中称，燃油压力调节器出故障会使发动机供油不稳。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p24:e1.  
- **presents_as**: 书中称，燃油压力调节器出故障会使发动机起动困难。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p24:e1.  
- **presents_as**: 书中称，燃油压力调节器出故障会使发动机加速无力。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p24:e1.  
- **fails_as**: 书中称：通道堵塞会造成燃油压力调节器故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p24:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p25:e1.  
- **fails_as**: 书中称：压力调节器里面的膜片损坏，也会造成燃油压力调节器故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p24:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p25:e1.  
- **leads_to**: 书中称：空气滤清器堵塞会造成发动机故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p25:e1.  
- **leads_to**: 书中称：汽油滤清器堵塞会造成发动机故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p25:e1.  
- **leads_to**: 书中称：机油滤清器堵塞会造成发动机故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p25:e1.  
- **requires_maintenance**: 因此书中要求空气滤清器应定期维护。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p25:e1.  
- **requires_maintenance**: 因此书中要求汽油滤清器应定期维护。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p25:e1.  
- **requires_maintenance**: 因此书中要求机油滤清器应定期维护。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p25:e1.  
- **covers_components**: “五、典型元件故障及其原因”依次讲了 7 类元件：ECM/PCM、传感器、接插件、喷油器、真空软管及其他管道、燃油压力调节器、滤清器。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p23:e3, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p24:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p25:e1.  
- **has_full_name**: HDS 是 Honda Diagnostic System 的缩写。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p25:e2.  
  Applicability: `{"make":"本田"}`  
- **described_as**: 书中称 HDS 是本田公司专用的诊断系统。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p25:e2.  
  Applicability: `{"make":"本田"}`  
- **illustrated_by**: 正文说明 HDS 如图1-14 所示。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p25:e2.  
  Applicability: `{"make":"本田"}`  
- **has_full_name**: HIM 是 Honda Interface Module 的缩写。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p25:e2.  
  Applicability: `{"make":"本田"}`  
- **used_with**: 书中指明：用于 HDS 与车辆通信的模块是 HIM。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p25:e2.  
  Applicability: `{"make":"本田"}`  
- **has_topic**: 第三节以“本田专用故障诊断仪”为题；本批页面只含它的开头两部分，即认识 HDS 和 HDS 的基本功能。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p25:e2.  
  Applicability: `{"make":"本田"}`  
- **has_caption**: 图1-14 的图注是“HDS 诊断系统”。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p25:e3.  
  Applicability: `{"make":"本田"}`  
- **depicts**: 照片里是一台电脑，屏幕上显示 Honda Diagnostic System 的画面；电脑前面有一台带指示灯的黑色盒状设备，并连着若干线缆。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p25:e3.  
  Applicability: `{"make":"本田"}`  
- **obtains**: 书中说，用诊断仪器做故障诊断时，主要取得的信息包括故障码（DTC）、冻结数据、数据列表，以及车载快摄数据。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p25:e4.  
- **describes_condition**: 书中认为这类信息对维修人员来说都很直观：只要按照维修手册里与 DTC 相对应的内容去检查，绝大多数情况下都能把车辆维修好。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p25:e4.  
- **describes_condition**: 但书中同时指出，实际当中很多故障并没有 DTC。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p25:e4.  
- **requires_when_no_dtc**: 对于没有 DTC 的故障，就需要对数据列表做数据分析。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p25:e4.  
- **has_function**: HDS 的基本操作第 1 项：“读取、清除故障码（DTC）”。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p25:e4.  
  Applicability: `{"make":"本田"}`  
- **has_function**: HDS 的基本操作第 2 项：“读取、清除冻结数据（Freeze Data）”。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p25:e4.  
  Applicability: `{"make":"本田"}`  
- **has_function**: HDS 的基本操作第 3 项：“读取数据列表（Data List）”。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p25:e4.  
  Applicability: `{"make":"本田"}`  
- **has_function**: HDS 的基本操作第 4 项：“车载快摄（Onboard Snapshot）”。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p25:e4.  
  Applicability: `{"make":"本田"}`  
- **has_function**: HDS 的基本操作第 5 项：“快摄（Snapshot）”。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p25:e4.  
  Applicability: `{"make":"本田"}`  
- **has_function**: HDS 的基本操作第 6 项：“行驶记录（Drive Recorder）”。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p25:e4.  
  Applicability: `{"make":"本田"}`  
- **has_function**: HDS 的基本操作第 7 项：“执行器检查（Inspection）”。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p25:e4.  
  Applicability: `{"make":"本田"}`  
- **has_function**: HDS 的基本操作第 8 项：“防起动系统匹配”。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p25:e4.  
  Applicability: `{"make":"本田"}`  
- **has_function**: HDS 的基本操作第 9 项：“智能钥匙系统匹配”。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p25:e4.  
  Applicability: `{"make":"本田"}`  
- **operates_on**: “读取、清除冻结数据”这项操作处理的对象是冻结数据。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p25:e4.  
  Applicability: `{"make":"本田"}`  
- **defined_as**: 冻结数据是 DTC 产生那一刻由电控单元自动记下的瞬时数据。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p25:e4.  
  Applicability: `{"make":"本田"}`  
- **records**: 车载快摄所记录的，是发动机、变速器系统的电控单元在 DTC 产生之前 15 s 的数据。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p25:e4.  
  Applicability: `{"make":"本田"}`  
- **records**: 快摄是把发动机或变速器系统在一段时间内的数据记录下来。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p25:e4.  
  Applicability: `{"make":"本田"}`  
- **records**: 行驶记录同样把发动机或变速器系统在一段时间内的数据记录下来。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p25:e4.  
  Applicability: `{"make":"本田"}`  
- **differs_from**: 行驶记录与快摄的不同在于：记录数据时可以把 HDS 与车辆的连接断开，由 HIM 随车记录数据，事后再把 HIM 里记录的数据转存到 HDS 里保存。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p25:e4.  
  Applicability: `{"make":"本田"}`  
- **defined_as**: 执行器检查是利用 HDS 对车上的各个执行器直接进行检测。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p25:e4.  
  Applicability: `{"make":"本田"}`  
- **has_symptom**: 案例1：2006年款广州本田飞度1.5L轿车，发动机在无负荷怠速下运转正常，但一加速就出现发抖。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p35:e1.  
- **has_diagnosis_step**: 案例1第1至3步：变速器置空档起动发动机，把加速踏板踩到底确认明显发抖；按现象推测可能与传感器或其控制线路、点火性能下降、燃油系统工作不良有关（书中用“可能”列举，未下定论）；读取故障码显示正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p35:e1.  
- **has_diagnosis_step**: 案例1第4至5步：拆点火线圈时发现较多污垢，清理后急加速检查发动机依旧抖动；检查点火正时未见异常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p35:e1.  
- **has_finding**: 案例1检查中发现车上装的火花塞不是原厂件；据车主反映在修理厂保养时换用了副厂空气滤清器和火花塞。书中维修小结把加速发抖、点火性能下降归因于使用了副厂件。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p35:e1.  
- **has_outcome**: 案例1处理结果：更换4个气缸的原厂火花塞和原厂空气滤清器后，急加速检查正常，路试感觉加速性能明显提高，故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p35:e1.  
- **has_note**: 案例1维修小结：做发动机保养时一定要用广州本田原厂配件，本车正是因保养中换用副厂件才出现加速发抖和点火性能下降。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p35:e1.  
- **has_symptom**: 案例2：广州本田飞度1.5L轿车，装L15A1发动机，已行驶3万km，发动机突然熄火之后再也起动不了。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p35:e2.  
- **has_diagnosis_step**: 案例2第1步：先做常规检查，发现散热器内冷却液严重不足。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p35:e2.  
- **has_diagnosis_step**: 案例2第2步：补加冷却液后再起动，散热器加水口处有冷却液喷出，发动机仍无法起动；书中据此提出气缸垫可能已损坏（保留“可能”的限定）。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p35:e2.  
- **has_finding**: 案例2第3步：拆下气缸盖检查，确认气缸垫已经裂损；换上新气缸垫装复发动机后，打开点火开关做起动检查。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p36:e1.  
- **has_diagnosis_step**: 案例2第4步：换垫起动后怠速不稳，变速杆挂入D位时怠速更不稳且发动机很快熄火；用HDS读取故障码为正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p36:e1.  
- **has_diagnosis_step**: 案例2第5步：在P位重新起动并暖机后，关闭空调与全部用电设备，怠速下读到MAP约40kPa、短期燃油调整ST约0.88、喷油时间约3.1ms；书中据此判断MAP与喷油时间均偏高、进气管真空度有下降趋势，认为可燃混合气过浓从而引起怠速不稳。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p36:e1.  
- **has_diagnosis_step**: 案例2第6步：变速杆挂入D位后怠速愈发不稳，MAP升到约70kPa、喷油时间达十几毫秒，发动机维持不久即熄火；书中认为MAP与喷油时间已出现异常数值。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p36:e1.  
- **has_diagnosis_step**: 案例2第7步：认真检查发动机进气系统，没有发现漏气；随后用HDS的行车记录仪对发动机做动态检查。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p36:e1.  
- **has_diagnosis_step**: 案例2第8步：采集起动过程曲线，不踩加速踏板怠速时发动机无法起动的波形显示进气管真空度形成不了、喷油过多、混合气浓到燃烧上限而点不着；踩下踏板后进气量增加、混合气变稀且节气门在中等负荷以上，发动机才勉强起动。起动后轻点加速踏板、节气门位置传感器TP约0.71V时，MAP出现小尖峰，时间轴上对应MAP约71kPa（书中注：气缸窜气已相当严重）、喷油时间约8.56ms，该瞬间发动机工作极不稳定。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p36:e1.  
- **has_finding**: 案例2第9至10步：书中由综合曲线分析判断怠速真空度无法形成而进气系统又不漏气，很可能是燃烧室密封不良；轻踩踏板时的尖峰波形很可能由气缸窜气引起；结合用户“一直开到熄火才停”的陈述，书中断定故障根源是冷却液缺失后发动机高温，引发气缸垫裂损、缸盖变形、散热器开锅乃至气门、活塞等部件的连锁损坏（书中对窜气波形与密封不良均保留“很可能”的表述）。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p36:e1.  
- **has_finding**: 案例2第11步（部分）：解体后拆下气门检查，气门工作面只有一小部分与气门座圈接触，座圈已经变形。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p36:e1.  
- **has_finding**: 案例2第11步（部分）：抽出活塞检查发现第3缸活塞环已经卡死，活塞也有轻微拉伤；书中指出这些机械损伤是缺少冷却液仍继续高温行驶造成的。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p36:e1.  
- **has_outcome**: 案例2第12步（处理结果）：重新铰削气门座圈并研磨气门，气缸与活塞损伤较轻故用细砂纸打磨后更换活塞环；装复后发动机起动顺畅，再用HDS行车记录仪采集各传感器综合参数一切正常，起动平顺、怠速工况正常，故障彻底排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p36:e1.  
- **has_symptom**: 案例3：2006年款广州本田飞度1.3L轿车，行驶11万km后出现早上着车时怠速不稳，热车之后故障依然存在。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p36:e2.  
- **has_diagnosis_step**: 案例3第1步：用HDS检查发动机动态数据流，发现存在1号点火线圈缺火的故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p37:e1.  
- **has_diagnosis_step**: 案例3第2步：该车型采用双点火线圈，把两个气缸的点火线圈互换替换后起动发动机，故障照旧，书中据此说明点火线圈本身没有故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p37:e1.  
- **has_finding**: 案例3第3步：拆下1号点火线圈对应的火花塞检查，发现火花塞上留有油迹，书中说明该缸点火技术状况不良。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p37:e1.  
- **has_diagnosis_step**: 案例3第4步：检查1号点火线圈插头未见松动；用试灯测插头接线侧试灯不亮，说明插头处电源没有供电。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p37:e1.  
- **has_finding**: 案例3第5步（判定）：拨开线束插头直接测1号点火线圈电源导线，试灯亮，说明故障在插头本身。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p37:e1.  
- **has_outcome**: 案例3处理结果：因该插头与点火系统线束一体、整换线束成本太高而车主不愿更换，遂剪下原插头，从旧线束上取一个插头替换并用胶布包扎；起动后怠速为650r/min（关闭其他用电设备），怠速不再发抖，故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p37:e1.  
- **has_symptom**: 案例4：2004年款三厢飞度，行驶1万多km，在行驶途中发动机忽然熄火，之后无法再起动。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p37:e2.  
- **has_diagnosis_step**: 案例4第1步：打开点火开关各指示灯正常；转动点火开关起动时起动机转动有力、转速足够，但发动机不起动。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p37:e2.  
- **has_diagnosis_step**: 案例4第2步：打开燃油箱盖后开点火开关2s听燃油泵，能听到泵起动的嘶嘶声；打开发动机舱拔开燃油进油管有燃油泵出，书中据此初步证明油路正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p37:e2.  
- **has_finding**: 案例4第3步：该车点火为本田i-DSI（智能型独立双点火），每缸有前后两个点火线圈与火花塞；取下1、2缸前点火线圈和火花塞，见火花塞沾有较多汽油液体；把火花塞插回点火线圈置于气缸盖上搭铁再起动，火花塞无跳火，书中表明点火系统存在故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p37:e2.  
- **has_diagnosis_step**: 案例4第4步：拔下点火线圈三芯插头，三根线分别为黑/黄（电源线）、白（电脑控制回路线）、黑（搭铁线）；开点火开关用万用表测黑/黄线，应为蓄电池电压但实测无电压。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p37:e2.  
- **has_finding**: 案例4第5步：按电路图查到驾驶人侧熔丝盒内14号与15号熔丝烧断，14号是前点火线圈熔丝、15号是后点火线圈熔丝；换新熔丝一开点火开关立刻又熔断，书中表明点火系统存在短路。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p37:e2.  
- **has_finding**: 案例4第6步：测熔丝盒内14、15号熔丝插座发现电源对搭铁短路，但线路检查正常；拔下全部点火线圈插头后短路消失；再把八个（前四后四）点火线圈逐一拆下测量，发现第2缸前、后两个点火线圈均内部短路。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p37:e2.  
- **has_diagnosis_step**: 案例4第7步：更换第2缸前、后点火线圈并装回全部线路与熔丝后发动机仍不能起动；检查发现蓄电池电量已明显下降，充足电后再起动，发动机有突突声但依旧起动不了。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p37:e2.  
- **has_diagnosis_step**: 案例4第8步（前半）：用本田专用HDS进入车辆电脑未读到故障码，数据流各信号正常；起动时发现发动机转速只有约90r/min，明显不正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p37:e2.  
- **has_finding**: 案例4第8步（后半）：发动机转速信号来自曲轴位置传感器，拆下该传感器测量电阻时发现其端部有非常明显的磨损；该传感器为电磁感应式，靠曲轴触发轮的转动获取发动机转速。本页至此为止，案例4尚未结束。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p37:e2.  
- **has_symptom**: 本页开头是上一案例的末尾：正常情况下曲轴位置传感器与曲轴触发轮之间留有间隙，不应磨损；本案例的完整故障现象和前半诊断在 pdf 37。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p38:e1.  
- **has_diagnosis_step**: 抬起车辆后发现油底壳曾碰撞并重新焊过；拆下油底壳后看到曲轴触发轮已经裂成三块，两块掉进油底壳，余下部分能提供给传感器的转速信号过低，发动机因此无法起动。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p38:e1.  
- **has_outcome**: 更换触发轮后发动机能够起动，HDS 数据流正常，故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p38:e1.  
- **has_note**: 本案例只抽到末段，车型、初始症状和前面的检查过程需从 pdf 37 补齐。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p38:e1.  
- **has_symptom**: 发动机怠速发抖；无负荷时实测怠速为 550r/min，而书列标准值为 700r/min±50r/min，明显偏低。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p38:e1.  
- **has_diagnosis_step**: 检修怠速控制系统后故障没有根本解决；进一步排查发现曲轴箱强制通风盖和油底壳后部有漏油痕迹，书中据此把原因归为相关密封件质量达不到使用要求。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p38:e1.  
- **has_outcome**: 更换新件并做适当处理后，故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p38:e1.  
- **has_symptom**: 怠速正常，但开空调后怠速不稳，行驶中加速无力。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p38:e1.  
- **has_diagnosis_step**: 常规检查发现节气门体和喷油器过脏；拆下手动清洗并用故障诊断仪重新匹配节气门，再用免拆清洗机清洗发动机油路。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p38:e1.  
- **has_outcome**: 清洗后起动发动机，怠速恢复正常，故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p38:e1.  
- **has_note**: 维修小结指出：节气门体重置后，需让发动机怠速运转 10min。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p38:e1.  
- **has_symptom**: 车速 40～60km/h 时车身抖动，高速行驶正常；此前因打滑大修变速器并更换全部离合器片和压板。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p38:e1.  
- **has_diagnosis_step**: HDS 检查发动机和 CVT 均无 DTC；各离合器无打滑，但 40～70km/h 时车速明显波动，TP 正常而发动机转速波动，主动带轮和从动带轮电磁阀数据也明显异常，书中据此按电磁干扰方向排查。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p38:e1.  
- **has_diagnosis_step**: 重点检查火花塞和点火线圈，更换火花塞后故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p38:e1.  
- **has_outcome**: 更换火花塞后故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p38:e1.  
- **has_note**: 维修小结认为故障由副厂火花塞造成电磁干扰；无 DTC 而电磁阀数据在特定区间持续波动时，可从排除电磁干扰入手。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p38:e1.  
- **has_symptom**: 行驶中突然熄火后发动机再也无法起动；此前一个月做过油电路保养。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p39:e1.  
- **has_diagnosis_step**: HDS 未读出发动机故障码，蓄电池电压正常；点火开关 ON（II）时喷油器 2P 插头电压为 12V，喷油器控制线路正常；燃油表测得系统没有油压。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p39:e1.  
- **has_diagnosis_step**: 拆燃油泵插头时发现插头松动，汽油滤清器上的插座粘有大量胶水，滤清器曾破裂并被人用胶粘接；燃油泵侧电源正常，泵总成插头已有烧蚀痕迹，书中据此判定燃油泵已烧毁。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p39:e1.  
- **has_outcome**: 更换燃油泵和汽油滤清器后，发动机工作正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p39:e1.  
- **has_note**: 维修小结提醒：接头松动、接触不良会烧毁燃油泵；出现异常要严格按维修程序处理，不能盲目应急。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p39:e1.  
- **has_symptom**: 低速行驶正常，高速时加速不良；路试到 85km/h 时发动机转速很难提高。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p39:e1.  
- **has_diagnosis_step**: 燃油管路无损坏或外部泄漏，发动机室各导线插头无松动或接触不良；怠速时用听诊器比较，3 缸喷油器工作声明显小于其他三个缸。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p39:e1.  
- **has_diagnosis_step**: 3 缸喷油器 1 号与 2 号端子之间电阻为 12Ω，阻值正常，但工作声异常，书中据此怀疑针阀卡滞；4 个喷油器在超声波清洗机上检测喷油量，确认 3 缸喷油量不足。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p39:e1.  
- **has_outcome**: 更换 3 缸喷油器后故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p39:e1.  
- **has_symptom**: 踩加速踏板时感觉踏板沉重、加速困难。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p40:e1.  
- **has_diagnosis_step**: 检查自动变速器电磁阀未见故障，清洗装复后试车故障依旧。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p39:e1.  
- **has_diagnosis_step**: 拆下火花塞见有胶质物，清洁后起动发动机又自行熄火，再拆下发现又积一层胶质物，书中据此判定为汽油质量差所致；对发动机进行油电路清洗。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p40:e1.  
- **has_outcome**: 清洗后自行熄火故障排除，建议车主用尽现油后改用 97 号汽油。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p40:e1.  
- **has_note**: 维修小结强调汽油质量对发动机工作性能影响很大。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p40:e1.  
- **has_symptom**: 早上着车后发动机怠速抖动；多次起动检查均正常，停放一夜后故障再现。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p40:e1.  
- **has_diagnosis_step**: 发动机室线路插头无接触不良或未插，油压正常；HDS 未显示发动机故障码，但数据流显示 2 缸缺火。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p40:e1.  
- **has_diagnosis_step**: 互换 2 缸与 3 缸点火线圈后，2 缸缺火消失而 3 缸开始缺火，书中据此判断 2 缸点火线圈在冷态下工作不良。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p40:e1.  
- **has_outcome**: 更换 2 缸点火线圈后怠速抖动消失，故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p40:e1.  
- **has_symptom**: 发动机起动时起动机运转无力。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p40:e1.  
- **has_diagnosis_step**: 打开机舱检查蓄电池外观，发现负极接线柱覆盖一层氧化物（图 2-1）；清洁负极接线柱后涂抹润滑脂（图 2-2）。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p40:e1.  
- **has_diagnosis_step**: 处理后再次起动发动机，运转正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p41:e1.  
- **has_outcome**: 故障彻底排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p41:e1.  
- **has_symptom**: 怠速正常，但开空调后怠速不稳，行驶中加速无力。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p41:e1.  
- **has_diagnosis_step**: 常规检查发现节气门体和喷油器过脏；拆下手动清洗（图 2-3），按相反顺序装回，再用免拆清洗机清洗燃油系统（图 2-4）。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p41:e1.  
- **has_diagnosis_step**: 最后用 HDS 对节气门体进行匹配，起动后读取数据流（图 2-5），怠速正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p41:e1.  
- **has_outcome**: 故障彻底排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p41:e1.  
- **has_note**: 维修小结同样指出：此车型节气门体重置后需让发动机怠速运转 10min。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p41:e1.  
- **has_symptom**: 急加速时发动机发抖，低速驾驶正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p43:e1.  
- **has_diagnosis_step**: 接燃油压力表测试，急加速时燃油压力反而下降，怀疑燃油滤清器堵塞；拆开燃油泵总成盖板（图 2-6），泄压后从油箱取出燃油泵总成（图 2-7），放在托盘内避免燃油洒入车内（图 2-8）。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p42:e1.  
- **has_diagnosis_step**: 分解燃油滤清器（图 2-9），按相反顺序安装新的滤清器（图 2-10），再把燃油泵总成装回油箱并确认线束插头与燃油管路连接可靠（图 2-11）。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p42:e1.  
- **has_diagnosis_step**: 起动发动机后路试，故障彻底排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p43:e1.  
- **has_outcome**: 故障彻底排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p43:e1.  
- **has_note**: 维修小结认为燃油滤清器堵塞造成瞬间供油不畅，从而出现急加速发抖。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p43:e1.  
- **has_symptom**: 发动机工作时气门摇臂发出敲击的“嗒嗒”声。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p43:e1.  
- **has_diagnosis_step**: 起动发动机确认噪声来自气门摇臂后，拆开气门室盖（图 2-12），再拆下气门摇臂紧固螺栓（图 2-13）。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p43:e1.  
- **has_finding**: 检查气门摇臂时发现其弹簧有折断痕迹（图 2-14），书中随后选择新的气门摇臂弹簧进行更换（图 2-15）。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p43:e1.  
- **shown_in_figure**: 图 2-1 为检查蓄电池外观的照片，图 2-2 为向接线柱添加润滑脂的照片。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p40:e2.  
- **shown_in_figure**: 图 2-12 为拆开气门室盖的操作照片，图 2-13 为拆卸气门摇臂紧固螺栓的操作照片。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p43:e2.  
- **has_diagnosis_step**: 气门摇臂弹簧异响案例的复装阶段：先按与拆卸相反的顺序装回气门摇臂弹簧组件（图2-16），随后用清洁剂将气门摇臂总成清洁干净（图2-17）。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p44:e1.  
- **has_diagnosis_step**: 清洁后按与拆卸相反的顺序装复气门摇臂总成（图2-18）。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p44:e1.  
- **has_outcome**: 全部装复后起动发动机检查气门弹簧（图2-19），异响消失，书中记录故障彻底排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p44:e1.  
- **has_note**: 本案例配图图题登记：图2-14 检查气门摇臂弹簧、图2-15 新的气门摇臂弹簧组件、图2-16 安装气门摇臂弹簧组件、图2-17 清洁气门摇臂总成、图2-18 安装气门摇臂总成、图2-19 起动发动机进行检查；reader 无图像输入，仅据 MD 文字层图题登记，未查看图像内容。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p44:e2.  
- **has_symptom**: 故障现象：车辆行驶过程中冷却液温度偏高，停车后看到冷却液从散热器溢出，同时发动机润滑油呈乳白色。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p45:e1.  
- **has_diagnosis_step**: 诊断步骤1-2：先查冷却系统与润滑油，机油乳白色并带泡沫，说明机油里已混入水；再逐缸检查火花塞，发现第 1 缸火花塞呈锈蚀状（图2-20），书中初步判断与水蒸气有关。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p45:e1.  
- **has_finding**: 诊断步骤3：打开散热器盖观察，冷却液中始终存在气泡，书中据此确定发动机气缸垫密封不良，导致冷却液泄漏进入润滑系统。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p45:e1.  
- **has_outcome**: 处理结果：更换发动机气缸垫，同时重新更换机油与冷却液，之后发动机工作正常，书中记录故障彻底排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p45:e2.  
- **has_symptom**: 故障现象：冷车起动发动机后挂 D、S、L 任一前进档都无法前行，此时 D 位指示灯闪烁，但倒档可以倒车；发动机预热约 15 min 后才能前进，行驶过程没有明显异常，热车状态下熄火再起动、挂档行驶也都正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p45:e3.  
- **has_diagnosis_step**: 诊断步骤1-2：先路试，车辆提速略迟钝但没有明显异常；再检查 CVT 变速器油面，高度在正常范围内。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p45:e3.  
- **has_finding**: 诊断步骤3：用本田专用 HDS 进入 CVT 系统检测，读到故障码 DTC34-1（P1885），即主动带轮转速传感器故障；检查该传感器的供电线、搭铁线和信号线均正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p45:e3.  
- **has_diagnosis_step**: 诊断步骤4：更换主动带轮转速传感器、用 HDS 清除故障码，再起动发动机并把档位分别放在 R、D、S、L 几秒，不久 D 位指示灯再次闪烁、P1885 故障重现；替换 ECM/PCM 后故障仍然存在。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p46:e1.  
- **has_diagnosis_step**: 诊断步骤5-6：检查油面时感觉 CVT 油偏脏，于是更换 CVT 专用油；第二天一早发现蓄电池亏电严重（测得电压低于 8.5 V），P 档退不出、起动机不转、喇叭也按不响，遂更换蓄电池。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p46:e1.  
- **has_diagnosis_step**: 诊断步骤7：更换蓄电池后冷车挂前进档起步约有 3 s 迟滞，之后 D 位灯不再闪烁；待冷却液温度正常（风扇运转）后进行起步离合器校准——起动发动机、打开前照灯、无负载，在 D 位把车开到 60 km/h，随后不踩制动踏板，拉驻车制动用超过 5 s 的时间减速直到停车；再试车确认起步离合器控制系统无障碍。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p46:e1.  
- **has_finding**: 诊断步骤8：对该变速器做失速测试，失速转速都在 2350～2650 r/min 的正常范围内，书中据此说明前进离合器、起步离合器和倒档制动器当前工作正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p46:e1.  
- **has_outcome**: 处理结果：再用 HDS 检测该车，无故障码，数据列表中各数值都在正常范围，书中记录故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p46:e1.  
- **has_symptom**: 故障现象：挂档瞬间变速器顶部发出一声“咔哒”异响；起动发动机后还伴有动力下降、怠速不稳、冷车难着车、间歇性自动熄火等表现。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p46:e2.  
- **has_finding**: 检查所见：车主保养不及时，发动机内机油和变速器齿轮油已变质或带有油脂沉积，节气门与油路也不畅；书中据此确定是加入了劣质油造成的。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p46:e2.  
- **has_outcome**: 处理结果：按里程和时间正常保养发动机、清洁相关部位，并换加优质变速器油，行驶一段时间后故障现象消失。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p46:e2.  
- **has_note**: 维修小结（书中观点）：国内油品质量参差不齐，再加上不按时保养变速器，会使变速器内齿轮油变质、传动元件润滑不良，最终引发本例故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p46:e2.  
- **has_symptom**: 故障现象：挂入 D 位或倒档时车辆出现抖动并熄火，起步之后行驶正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p46:e3.  
- **has_diagnosis_step**: 诊断步骤1：用 HDS 读取发动机动态数据流（表2-1），变速器挂入档位后发动机转速降到 422 r/min，TP 传感器正常，MAP 达 76 kPa，喷油脉宽 9.22 ms；书中分析这说明发动机电脑在加大喷油以提升怠速但转速并未上升，而空档时怠速加速正常，因此判断转速下降是变速器故障引起的。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p46:e3.  
- **has_note**: 表2-1 发动机数据流表登记的实测值：发动机转速 422 r/min；TP 传感器 0.0°；MAP 传感器 76 kPa；喷油器 9.22 ms。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p47:e1.  
- **has_diagnosis_step**: 诊断步骤2：读取 CVT 前进档数据流（表2-2），主动带轮转速与从动带轮转速的变化都正常，书中据此说明钢带没有打滑。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p47:e4.  
- **has_note**: 表2-2 CVT 数据流表登记的实测值：发动机转速 486 r/min；主动带轮转速 365 r/min；从动带轮转速 193 r/min。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p47:e2.  
- **has_finding**: 诊断步骤3：读取起步离合器数据流（表2-3），起步离合器滑移率为 0，说明没有动力传递；起步离合器控制电磁阀为 0.00 A（正常应在 0.4 A 左右），无电压供给，此时离合器应处于无油压的分离状态，但发动机仍发抖，书中判断是起步离合器卡滞、分离不开导致发动机发抖。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p47:e4.  
- **has_note**: 表2-3 起步离合器数据流表登记的实测值：发动机转速 486 r/min；起步离合器滑移率 0%；D 位指示器为打开（绿色、正常）；起步离合器控制电磁阀 0.00 A。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p47:e3.  
- **has_finding**: 诊断步骤4：拆下起步离合器并分解，发现其内部胶圈有磨损痕迹，导致活塞回位卡滞。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p47:e4.  
- **has_outcome**: 处理结果：更换起步离合器后试车，挂档抖动、熄火的现象未再出现，书中记录故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p47:e4.  
- **has_symptom**: 故障现象：车辆行驶 6.2 万 km 后出现挂入 D 位时发动机自动熄火。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p47:e4.  
- **has_diagnosis_step**: 诊断步骤1-2：先用 HDS 读故障码，显示为换档开关故障，更换该开关后检查故障仍存在；经认真检查确认发动机本身没有故障，再更换火花塞试车，故障依旧。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p47:e4.  
- **has_finding**: 诊断步骤3：根据维修经验将变速器阀体拆下清洗，发现阀体内油污较多，书中说明电磁阀内发生了卡滞。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p47:e4.  
- **has_outcome**: 处理结果：把变速器阀体清洗干净并晾干，装复后试车，故障症状消除，书中记录故障彻底排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p47:e4.  
- **has_symptom**: 故障现象：车辆在行驶中加速时自动变速器出现严重冲击，低速行驶时则一切正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p47:e4.  
- **has_diagnosis_step**: 诊断步骤1：起动 HDS 故障诊断仪（图2-21），读取自动变速器控制系统的信息，没有发现任何故障码。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p48:e1.  
- **has_diagnosis_step**: 诊断步骤2：询问车主得知，该车此前因自动变速器壳体破裂而更换过变速器，且更换后一直正常；按书中维修经验，这类冲击一般是自动变速器内残留碎片造成的，因此建议车主做自动变速器免拆清洗。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p48:e1.  
- **has_diagnosis_step**: 诊断步骤3-5：把自动变速器免拆清洗机连接到变速器上（图2-22），按规定加注自动变速器油（图2-23），然后起动免拆清洗机让其自动完成清洗（图2-24）。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p48:e1.  
- **has_outcome**: 处理结果：拆下清洗机连接管路，同时确认自动变速器油液处于规定位置，随后起动车辆路试，故障现象消除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p48:e1.  
- **has_note**: 本案例配图图题登记：图2-21 起动 HDS 故障诊断仪、图2-22 连接自动变速器免拆清洗机、图2-23 添加自动变速器油、图2-24 起动自动变速器免拆清洗机；reader 无图像输入，仅据 MD 文字层图题登记，未查看图像内容。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p48:e2.  
- **may_indicate**: 表2-4 制动不灵行：连续踩几次制动踏板、踏板能踩到底但没有反应时，可能原因是制动主缸故障——主缸内制动液不足或储液箱盖通气口堵塞；主缸内活塞皮碗、橡胶圈老化变形；主缸活塞与缸体磨损严重而松旷漏油、活塞回位弹簧过软或自由长度不够；回油阀密封不良；出油阀弹簧过软、折断或油阀密封不良等。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p49:e1.  
- **has_diagnosis_step**: 表2-4 给出的对应检查顺序：先查制动主缸内有无制动液、储液箱盖通气口是否堵塞；再查制动管路是否有破裂或接头严重漏油；然后查机械连接机构是否脱落；若以上都正常，最后检查主缸内活塞皮碗、橡胶圈是否老化、变形。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p49:e1.  
- **may_indicate**: 表2-4 制动不灵行：连续踩几次制动踏板、踏板能升高时，可能原因是前制动器卡钳故障——活塞油封老化发胀、活塞卡滞；活塞与缸体磨损过量而松旷漏油；活塞防护套损坏等。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p49:e1.  
- **has_diagnosis_step**: 表2-4 给出的分支检查：若踩下踏板后踏板能升高且制动效果有好转，检查踏板自由行程和车轮制动器间隙；若踩住踏板后踏板缓慢下降，检查制动管路是否破裂或接头漏油，以及主缸活塞皮碗是否损坏、回位弹簧是否损坏、回油阀密封是否良好；若踩下踏板有弹性感，说明液压制动管路内进入空气或制动液受热汽化；若踩踏板时主缸推杆与活塞碰击发响，应检修制动主缸。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p49:e1.  
- **may_indicate**: 表2-4 制动不灵行还列出制动器其他可能原因：制动片磨损严重或接触面积过小；制动盘厚度变薄或表面凹凸不平；制动鼓失圆、带沟槽或磨损过薄；踏板自由间隙过大；制动管路掺入空气或制动液汽化形成气堵；制动油管凹瘪、接头松脱漏油，或制动软管老化、破裂、堵塞等。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p49:e1.  
- **has_diagnosis_step**: 表2-4 给出的另一分支：踩下制动踏板感觉踏板发“硬”且制动效能差时，若个别车轮制动效能不良，检查该轮制动软管是否老化堵塞，管路正常则检查车轮制动钳；若各车轮制动效能都不良，检查制动主缸活塞皮碗、密封圈或活塞有无卡滞，主缸工作正常时则重点检查车轮制动钳或制动轮缸。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p49:e1.  
- **may_indicate**: 表2-4 制动跑偏行的可能原因之一：左右轮胎的气压、花纹或磨损程度不一致。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p49:e2.  
- **has_note**: 表2-4 对“左右轮胎气压、花纹或磨损程度不一致”给出的排除方法：调整左右轮胎气压，或更换轮胎。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p49:e2.  
- **may_indicate**: 表2-4 制动跑偏行的可能原因之二：左右车轮轴承拧紧程度不一致，或个别轴承损坏。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p49:e2.  
- **has_note**: 表2-4 对“左右车轮轴承拧紧不一、个别轴承损坏”给出的排除方法：按照规定力矩拧紧左右车轮轴承，或更换已损坏的轴承。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p49:e2.  
- **may_indicate**: 表2-4 制动跑偏行的可能原因之三：左右车轮所用制动片的材料不一致。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p49:e2.  
- **has_note**: 表2-4 对“左右车轮制动片材料不一致”给出的排除方法：全部更换为原厂制动片。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p49:e2.  
- **may_indicate**: 表2-4 制动跑偏行的可能原因之四：左右车轮制动轮缸的技术状况不统一。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p49:e2.  
- **has_note**: 表2-4 对“左右车轮制动轮缸技术状况不统一”给出的排除方法：更换为统一的制动轮缸。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p49:e2.  
- **may_indicate**: 表2-4 制动跑偏行的可能原因之五：左右制动盘在工作中的变形程度与工作粗糙面不一致。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p49:e2.  
- **has_note**: 表2-4 对“左右制动盘变形程度和工作粗糙面不一”给出的排除方法：修理或更换左右制动盘。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p49:e2.  
- **may_indicate**: 表2-4 制动跑偏行的可能原因之六：单边制动管路凹瘪、阻塞或漏油，或单边制动管路内混有气泡。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p49:e2.  
- **has_note**: 表2-4 对“单边制动管路凹瘪、阻塞、漏油或管内气泡”给出的排除方法：更换损坏的制动管，或排除管路故障。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p49:e2.  
- **may_indicate**: 表2-4 制动跑偏行的可能原因之七：单边制动蹄与支承销配合过紧或出现锈蚀。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p49:e2.  
- **has_note**: 表2-4 对“单边制动蹄与支承销配合过紧或锈蚀”给出的排除方法：修理或更换支承销。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p49:e2.  
- **may_indicate**: 表 2-4：制动拖滞（松开制动踏板后全部或个别车轮的制动作用不能完全解除，使车辆起步、加速行驶困难）的可能原因包括踏板无自由行程、主缸回位弹簧失效、回油孔堵塞卡死、轮缸油管破裂或堵塞、制动盘与制动钳密封圈故障等；对应排除方法为调整踏板自由行程或换踏板总成、修理或更换制动主缸、更换密封圈、更换轮缸油管、修理或更换制动盘与制动轮缸。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p50:e1.  
- **may_indicate**: 表 2-4：行车制动不良（拉紧驻车制动器汽车很容易起步，或在斜坡上停车时拉紧制动器汽车不能停止）的可能原因有驻车操纵机构自由行程过大、驻车制动器间隙过大、驻车制动鼓磨损失圆或有沟槽且与制动片接触面积过小；排除方法为调整操纵机构自由行程、调整驻车制动器间隙、修理或更换驻车制动鼓。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p50:e1.  
- **may_indicate**: 表 2-4：制动失效（踩下制动踏板时一点儿制动效果也没有）的原因列为主缸无油或缺油、管道破裂或接头严重漏油、制动机件脱落或损坏等；排除时先检查各管道和接头是否漏油、各机件连接部位有无松脱损坏、主缸与轮缸技术状况是否良好，发现故障应及时修理或更换。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p50:e1.  
- **may_indicate**: 表 2-4：制动发咬（踩下制动踏板后汽车起步和加速困难，行驶一定里程后制动盘或制动鼓发热）的原因包括踏板无自由行程、回油孔堵塞、制动液过脏黏度大、皮碗与橡胶圈老化变形、回位弹簧过软或活塞卡滞；排除方法分两种情形：全车发咬时检查并调整踏板自由行程，打开储液室盖连续踩踏板观察回油，回油缓慢或不回油时检查制动液是否太脏或黏度过大并更换；个别车轮发咬时支起该轮拧松排气阀，若制动液急喷出后制动回位则检查油管是否堵塞，放液后制动蹄仍不能回位则检查制动器间隙，以上均正常则检修或更换制动轮缸。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p50:e1.  
- **may_indicate**: 表 2-4：ABS 指示灯亮起的原因列为调制器控制装置故障、ABS 电磁阀故障、轮速传感器故障、前轮轴承或后毂轴承装置故障及相关线路故障等；对应排除方法为更换调制器控制装置、更换轮速传感器、更换前轮轴承或后毂轴承装置、排除相关线路断路短路或接触不良故障。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p50:e1.  
- **may_indicate**: 表 2-5：驾驶人侧和乘客侧出风口温度变化超过规定（空调制冷性能不良，输出高压与吸入低压压力均低）时，可能原因是空调内制冷剂不足；排除方法为回收制冷剂、重新抽真空、添加制冷剂。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p52:e3.  
- **may_indicate**: 表 2-5：高压压力异常偏高，若空调压缩机停止压缩后压力迅速降至 196kPa 然后逐渐下降，可能原因是系统中有空气；排除方法为回收制冷剂、重新抽真空、添加制冷剂。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p52:e3.  
- **may_indicate**: 表 2-5：高压压力异常偏高，当用水冷却空调冷凝器时观察孔玻璃上未出现气泡，可能原因是系统中制冷剂过量；排除方法为回收多余的制冷剂、重新抽真空、按规定量重新加注。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p52:e3.  
- **may_indicate**: 表 2-5：高压压力异常偏高，若通过空调冷凝器的气流减少或无气流流过，可能原因是冷凝器或散热器散热片堵塞、或空调冷凝器或散热器风扇运转不正常；排除方法为将异物清理干净、检查电压和风扇转速、检查风扇旋转方向。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p52:e3.  
- **may_indicate**: 表 2-5：高压压力异常偏高，若至空调冷凝器的管路过热，可能原因是系统中制冷剂无法流动；该行排除方法栏原文仅写“管路堵塞”。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p52:e3.  
- **may_indicate**: 表 2-5：输出压力异常偏高，若空调压缩机停止工作时高压侧和低压侧压力保持平衡、低压压力比正常偏高，可能原因是空调压缩机高压阀故障或密封垫故障；排除方法为更换空调压缩机。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p53:e1.  
- **may_indicate**: 表 2-5：吸入（低压端）压力异常偏低，若膨胀阀出口无霜冻且低压表指示真空，可能原因是膨胀阀故障或系统内有水分；排除方法为更换膨胀阀，或回收、抽真空以及按规定量重新充加注。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p53:e1.  
- **may_indicate**: 表 2-5：吸入（低压端）压力异常偏低，若膨胀阀无霜冻且低压管路不冷、低压表指示真空，可能原因是膨胀阀冻住（系统中有湿气）或膨胀阀故障；排除方法为更换膨胀阀，或回收、抽真空以及按规定量重新充加注。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p53:e1.  
- **may_indicate**: 表 2-5：吸入（低压端）压力异常偏低，若排放温度低、通风口气流受阻，可能原因是蒸发器冻结；排除方法为在空调压缩机关闭的条件下运转风扇，然后检查蒸发器温度传感器。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p53:e1.  
- **may_indicate**: 表 2-5：吸入（低压端）压力异常偏低，若膨胀阀霜冻，可能原因是膨胀阀堵塞；排除方法为清理或更换。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p53:e1.  
- **may_indicate**: 表 2-5：吸入（低压端）压力异常偏低，若储液箱/干燥器出口冷而进口热（运行过程中必须是热的），可能原因是储液箱/干燥器堵塞；排除方法为更换储液箱/干燥器。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p53:e1.  
- **may_indicate**: 表 2-5：吸入（低压端）压力异常偏低，若观察孔玻璃上出现过量气泡且空调冷凝器不热，可能原因是系统中制冷剂不足；排除方法为排除泄漏故障，回收、抽真空以及按规定量重新充注，并按需要充注。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p53:e1.  
- **may_indicate**: 表 2-5：吸入压力异常高，若低压软管和维修接口比蒸发器周围温度低，可能原因是膨胀阀开启时间过长；排除方法为修理或更换膨胀阀。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p53:e1.  
- **may_indicate**: 表 2-5：吸入压力异常高，当用水冷却空调冷凝器时吸入压力下降，可能原因是系统中制冷剂过量；排除方法为回收制冷剂、重新抽真空、添加制冷剂。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p53:e1.  
- **may_indicate**: 表 2-5：吸入压力异常高，若空调压缩机停止工作时高低压迅速平衡、运行时高低压指示均来回波动，可能原因是密封垫故障、高压阀故障或异物黏附在高压阀上；排除方法为更换空调压缩机。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p53:e1.  
- **may_indicate**: 表 2-5：吸入和输出压力过高，若空调冷凝器中流过的气流减小，可能原因是冷凝器或散热器散热片堵塞、或冷凝器或散热器风扇运转不正常；排除方法为将异物清理干净、检查电压和风扇转速、检查风扇旋转方向。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p53:e1.  
- **may_indicate**: 表 2-5：吸入和输出压力过高，当用水冷却空调冷凝器时观察孔玻璃上未出现气泡，可能原因是系统中制冷剂过量；排除方法为排放、抽真空以及按规定量重新充注。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p53:e1.  
- **may_indicate**: 表 2-5：吸入和输出压力过低，若低压软管及金属接头比蒸发器温度低，可能原因是低压软管部件堵塞或扭结；排除方法为修理或更换低压软管部件。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p53:e1.  
- **may_indicate**: 表 2-5：吸入和输出压力过低，若与储液箱/干燥器周围相比膨胀阀周围的温度过低，可能原因是高压管路堵塞；排除方法为修理或更换高压管路。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p53:e1.  
- **may_indicate**: 表 2-5：制冷剂泄漏，若空调压缩机离合器脏，可能原因是空调压缩机轴封泄漏；排除方法为更换空调压缩机。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p54:e1.  
- **may_indicate**: 表 2-5：制冷剂泄漏，若空调压缩机螺栓脏，可能原因是螺栓周围泄漏；排除方法为拧紧螺栓或更换空调压缩机。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p54:e1.  
- **may_indicate**: 表 2-5：制冷剂泄漏，若空调压缩机密封垫被油浸湿，可能原因是密封垫泄漏；排除方法为更换空调压缩机。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p54:e1.  
- **may_indicate**: 表 2-5：制冷剂泄漏，若空调管路接头脏，可能原因是 O 形密封圈泄漏；排除方法为清洁空调安装部件并更换 O 形密封圈。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p54:e1.  
- **has_symptom**: 案例 1：该车前两天因行驶噪声大检查并更换了左前轮轴承，试车噪声问题解决，但 ABS 灯点亮；更换轴承时把左前轮 ABS 传感器搞坏，更换传感器后故障仍不能排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p51:e1.  
- **has_diagnosis_step**: 案例 1 诊断步骤 1：用本田专用检测仪 HDS 读取 ABS 系统故障码和数据流，结果指示左前磁性编码器故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p51:e1.  
- **has_diagnosis_step**: 案例 1 诊断步骤 2：在举升机上起动发动机并挂入 D 位让前轮空转，观察数据流时右前轮速度随轮速变化，而左前轮无信号输出，书中由此判断 ABS 灯点亮是左前轮问题造成的。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p51:e1.  
- **has_finding**: 案例 1 诊断步骤 3：询问客户得知刚换过左前轮轴承，拆解后发现是轴承装反，导致轮速传感器无法获取磁脉冲信号。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p51:e1.  
- **has_outcome**: 案例 1 处理结果：重新正确安装轴承，清除故障码，试车后故障现象消失。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p51:e1.  
- **has_note**: 案例 1 维修小结：书中说明广州本田采用的此种新型 ABS 传感器与传统脉冲传感器完全不同，其内部集成 IC 芯片，磁性编码器是由磁性材料制成的磁环、外形类似轴承防尘套、安装在轴承上起防尘作用；更换轴承时务必注意不得装反、不得使磁性编码器变形。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p51:e1.  
- **has_symptom**: 案例 2：该车行驶了 8.7 万 km 后，紧急制动时制动出现异响，并且伴随着车身发抖。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p51:e2.  
- **has_diagnosis_step**: 案例 2 诊断步骤 1：首先检查制动液，发现制动液位低于规定位置，于是添加制动液到指定位置。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p51:e2.  
- **has_finding**: 案例 2 诊断步骤 2（部分）：拆下 4 个轮胎检查制动皮，厚度均为 5.5mm 以上，大于维修极限 1.6mm，属正常状态。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p51:e2.  
- **has_finding**: 案例 2 诊断步骤 2（部分）：发现前面 2 个制动盘表面有凹凸不平的槽，书中说明这是制动盘表面不平整导致制动发抖。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p51:e2.  
- **has_finding**: 案例 2 诊断步骤 3：检查前制动盘厚度为 20.2mm，大于维修极限，于是建议车主对制动盘进行处理。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p51:e2.  
- **has_diagnosis_step**: 案例 2 诊断步骤 4-5：制动盘处理完毕后，拿砂纸把前制动皮与制动盘贴合的接触面磨平，再装回制动盘与制动片；试车时制动已比较平稳，可是抖动依旧存在。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p51:e2.  
- **has_finding**: 案例 2 诊断步骤 6：经过仔细检查发现右前减振器有油迹。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p51:e2.  
- **has_outcome**: 案例 2 处理结果：换上新的右前减振器后再试车，抖动等症状不再出现，故障被彻底排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p51:e2.  
- **has_note**: 案例 2 维修小结：书中认为该车因制动盘不平整，踩制动过程中振动较大、导致车身不稳定，更换减振器后故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p51:e2.  
- **has_symptom**: 案例 3：该车制动不灵敏，甚至有时出现抖动的现象。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p51:e3.  
- **has_diagnosis_step**: 案例 3 诊断步骤 1：先试驾确认故障，车速到 60km/h 后进行紧急制动，ABS 能够正常工作，书中据此说明是常规制动失效。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p51:e3.  
- **has_finding**: 案例 3 诊断步骤 2：制动管路、制动皮、制动盘等检查下来均无异常；把制动轮缸拆下细看，见左前一只带有油渍，表明该轮缸工作不正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p51:e3.  
- **has_diagnosis_step**: 案例 3 诊断步骤 3：分解该轮缸，将其清洗干净后重新组装，安装时更换所有的密封件。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p52:e1.  
- **has_outcome**: 案例 3 处理结果：更换制动液并进行排空后，试车一切正常，故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p52:e1.  
- **has_note**: 案例 3 维修小结：书中认为轮缸内比较脏导致轮缸工作时发生卡滞；并强调添加制动液时一定要使用原厂指定的制动液、不能与其他品牌混合使用，否则将会影响制动效果。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p52:e1.  
- **has_symptom**: 案例 4：该车行驶了 6.3 万 km，制动不均匀，有跑偏的现象。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p52:e2.  
- **has_diagnosis_step**: 案例 4 诊断步骤 1：首先检查制动软管，没有出现扭结或损坏，制动液正常，制动钳活塞也没有卡滞或工作不正常的情况。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p52:e2.  
- **has_diagnosis_step**: 案例 4 诊断步骤 2：检查制动钳构件和制动片，没有松动、损坏或严重磨损的现象。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p52:e2.  
- **has_finding**: 案例 4 诊断步骤 3：试车时发现右前悬架有异常响声，停车检查发现右前上摆臂安装螺栓松动，以规定力矩拧紧后试车，故障有所缓解。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p52:e2.  
- **has_finding**: 案例 4 诊断步骤 4：把左前制动钳表面的泥巴清理掉之后，看到钳体存在开裂的异常，据此判定该制动钳已经损坏，随后将其换新。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p52:e2.  
- **has_outcome**: 案例 4 处理结果：更换制动钳后进行重新排空、添加制动液，试车一切正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p52:e2.  
- **has_note**: 案例 4 维修小结：书中认为驾驶人驾驶不小心，使该制动钳受到石头冲击导致开裂，从而引起制动性能下降。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p52:e2.  
- **has_symptom**: 案例 5：该车空调有时制冷有时不制冷（间歇性制冷），之前已换过压缩机电磁离合器，但故障仍旧存在。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p54:e2.  
- **has_diagnosis_step**: 案例 5 诊断步骤 1：先查空调冷凝器风扇和管路压力，两者都正常，由此判断空调系统的高压保护与热保护均无故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p54:e2.  
- **has_diagnosis_step**: 案例 5 诊断步骤 2：对压缩机离合器、蒸发器温度传感器线路等逐一检查未发现异常；此时空调不制冷，且散热器风扇运转正常、电磁离合器电源正常，于是怀疑电磁线圈故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p54:e2.  
- **has_finding**: 案例 5 诊断步骤 3：给压缩机离合器接上蓄电池电压，用一字螺钉旋具靠近试磁力，旋具立刻被吸到压缩机带轮上，可见电磁线圈是正常的。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p54:e2.  
- **has_finding**: 案例 5 诊断步骤 4：断电情况下用塞尺检查离合器间隙约为 0.75mm（书中图 2-25 示意），不在规定的技术范围内（标准间隙 0.3～0.65mm），说明离合器间隙不正确，应进行调整。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p54:e2.  
- **has_outcome**: 案例 5 处理结果：将离合器压盘拆下，更换调整垫片（书中图 2-26 示意），使间隙在规定技术范围内，安装压缩机后起动车辆，压缩机正常制冷。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p54:e2.  
- **has_note**: 案例 5 维修小结：书中指出离合器间隙过大引起的空调系统间歇性制冷现象比较少见，所以维修过程中要对所有存在的故障疑点进行逐一检查。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p54:e2.  
- **has_symptom**: 案例 6：该车空调制冷效果变差，而且出风口风量变小。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p55:e1.  
- **has_finding**: 案例 6 诊断步骤 1：首先将空调格拆下，发现滤芯附有厚厚的一层灰尘；更换空调滤芯后检查风量明显变大，但空调还是不冷。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p55:e1.  
- **has_finding**: 案例 6 诊断步骤 2：检查制冷系统管路没有发现泄漏痕迹，但发现冷凝器过脏，使用压缩风枪将灰尘和泥沙吹干净。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p55:e1.  
- **has_finding**: 案例 6 诊断步骤 3：将空调压力歧管连接至制冷管路，发动机怠速时打开 A/C 开关，发现低压压力为 120kPa，书中据此说明制冷剂不足。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p55:e1.  
- **has_diagnosis_step**: 案例 6 诊断步骤 4：给空调制冷系统添加制冷剂，当发动机转速为 2000r/min 时，歧管压力表低压侧为 220kPa、高压侧为 1550kPa，并且空调明显变凉。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p55:e1.  
- **has_outcome**: 案例 6 处理结果：关闭所有的门窗，将温度计放置中央出风口，5min 后温度计显示为 6℃，说明空调制冷正常，故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p55:e1.  
- **has_symptom**: 案例 7：该车空调制冷系统不能起动。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p55:e2.  
- **has_diagnosis_step**: 案例 7 诊断步骤 1：先确认故障现象，将点火开关转至 ON（Ⅱ）位置，在所有转速位置检查鼓风机，发现鼓风机电动机在所有转速位置都能正常工作，但两个风扇和空调压缩机都不工作，书中据此说明空调控制单元可能存在故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p55:e2.  
- **has_diagnosis_step**: 案例 7 诊断步骤 2：将点火开关转至 LOCK（0）位置，断开空调控制单元 36 针插接器，再将点火开关转至 ON（Ⅱ）位置，测量空调控制单元 36 针插接器 26 号端子和车身搭铁之间的电压，结果没有电压，说明该线路存在断路或空调压力开关故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p55:e2.  
- **has_diagnosis_step**: 案例 7 诊断步骤 3：将点火开关转至 LOCK（0）位置，断开空调压力开关 2 针插接器，再将点火开关转至 ON（Ⅱ）位置，测量该插接器 1 号端子（红色）和车身搭铁之间的电压为 12V，说明 MICU 供电正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p55:e2.  
- **has_finding**: 案例 7 诊断步骤 4：使用万用表检查空调压力开关 1 号和 2 号端子之间没有导通，说明该压力开关存在故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p55:e2.  
- **has_outcome**: 案例 7 处理结果：换上新的空调压力开关再起动空调系统，压缩机恢复工作，故障完全消除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p55:e2.  
- **has_symptom**: 一辆2006年款广州本田雅阁2.4L轿车行驶约8万km，新装的蓄电池仅用了一个星期就反复亏电，发动机无法正常起动。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p56:e1.  
- **has_note**: 书中分析该车蓄电池亏电主要有三类原因：车辆后加装的防盗器、音响、倒车雷达及导航等设备引起漏电；交流发电机不发电；原车音响、座椅加热器等电气元器件故障引起漏电。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p56:e1.  
- **may_indicate**: 书中列出蓄电池亏电的可能原因之一：车辆后加装设备（如防盗器、音响、倒车雷达及导航设备）导致漏电。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p56:e1.  
- **may_indicate**: 书中列出蓄电池亏电的可能原因之一：交流发电机不发电。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p56:e1.  
- **may_indicate**: 书中列出蓄电池亏电的可能原因之一：原车某些电气元器件（如音响和座椅加热器）故障导致漏电。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p56:e1.  
- **has_diagnosis_step**: 拆下蓄电池负极线，把试灯串接在负极接线柱与负极线之间；试灯接入时闪几次后熄灭，约5s后重新点亮且不再熄灭，据此确认电路中确实存在漏电。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p56:e2.  
- **has_diagnosis_step**: 确认车辆无后加装设备，挂入P位、拔出点火钥匙并关闭所有用电设备后再次串入试灯；试灯点亮后先拔发动机舱熔丝/继电器盒内22号熔丝，试灯立即熄灭，由此判定22号熔丝所辖支路中存在漏电。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p56:e2.  
- **has_finding**: 查电路图知22号熔丝分出2条支路，其中一条去往交流发电机；实测发电机输出电压正常，该支路故障被排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p56:e2.  
- **has_diagnosis_step**: 22号熔丝的另一条支路经4号、8号、10号、15号、19号、20号和23号熔丝供电；依次拔下这些熔丝，拔到20号熔丝时试灯立即熄灭，由此确定漏电点在20号熔丝之后的线路中。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p56:e2.  
- **has_diagnosis_step**: 20号熔丝经12～17号熔丝为6条支路供电；将20号熔丝装复原位后依次拔下12～17号熔丝，拔到17号熔丝时试灯立即熄灭，由此确定17号熔丝所辖支路漏电。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p56:e2.  
- **has_finding**: 查电路图发现17号熔丝为前排乘客侧电动座椅滑动电动机供电；检查发现该座椅前后移动电动机开关的开关盖将开关卡滞在前移位置，把开关盖装回原位后试灯熄灭，反复试验故障未再出现。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p57:e1.  
- **has_outcome**: 修复右前座椅电动机前后移动开关后，蓄电池亏电故障彻底排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p57:e1.  
- **has_symptom**: 一辆2008年款广州本田雅阁2.0L轿车（配置R20A3发动机）早上无法正常起动。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p57:e2.  
- **has_diagnosis_step**: 现场确认起动机能运转但运转无力；用万用表测得蓄电池电压在12.4V以上，说明蓄电池没有故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p57:e2.  
- **has_diagnosis_step**: 用试灯检查起动线路并更换起动机断电继电器后进行起动试车，故障依旧。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p57:e2.  
- **has_finding**: 起动几次后发现蓄电池负极连接接头异常过热，说明车身搭铁存在接触不良；进一步检查发现蓄电池负极导线与发动机机体的搭铁连接松动。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p57:e2.  
- **has_outcome**: 将松动的搭铁连接重新紧固后，发动机正常起动，故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p57:e2.  
- **has_symptom**: 一辆2007年款广州本田雅阁2.4L轿车行驶约9.6万km，出现发动机起动困难。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p57:e3.  
- **has_diagnosis_step**: 检查蓄电池电压正常；火花塞无潮湿或积炭现象；把燃油压力表接入燃油管路起动发动机，测得油压360kPa，在正常技术范围内。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p57:e3.  
- **has_finding**: 起动时感觉起动机运转无力；考虑到该车已行驶约10万km，怀疑起动机保养不当，拆下起动机单独测试，仍运转无力。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p57:e3.  
- **has_finding**: 分解起动机后发现电刷磨损严重，已经达到极限位置。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p57:e3.  
- **has_outcome**: 用细砂纸把换向器表面打磨一遍，再装回去，发动机便能正常起动，故障随之排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p57:e3.  
- **has_symptom**: 一辆2008年款广州本田雅阁2.0L轿车的起动机出现异常的响声。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p57:e4.  
- **has_finding**: 起动发动机时，起动瞬间出现咔哒的响声，发动机正常起动后异响消除；根据故障现象确认为起动机齿轮损坏。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p57:e4.  
- **has_finding**: 拆下并分解起动机，发现起动机齿轮严重磨损且齿轮上有裂痕；由于齿轮不能单独拆开，需要更换超速离合器总成。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p57:e4.  
- **has_outcome**: 装复时给内部轴承添加润滑剂进行保养，之后起动发动机一切正常，故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p57:e4.  
- **has_symptom**: 一辆2008年款广州本田雅阁2.0L轿车行驶4.9万km后，出现充电指示灯间歇性点亮。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p58:e1.  
- **has_finding**: 起动发动机并将转速升至2000r/min，接通前照灯后用万用表测交流发电机端电压，电压在12.5～14.5V之间变化，低于13.9～15.1V的标准值，说明发电机发电量稍微偏低。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p58:e1.  
- **has_finding**: 拆下并分解发电机，内部有较多黑色粉末状异物，电刷严重磨损。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p58:e1.  
- **has_diagnosis_step**: 更换发电机电刷装复后起动检查，电压恢复正常但指示灯仍间歇点亮，说明充电电路仍有故障；用HDS对仪表控制模块做自诊断测试，进入自诊断模式时充电系统指示灯闪烁正常，说明仪表没有故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p58:e1.  
- **has_outcome**: 查看维修手册并对电路测试均未发现故障，对ECM/PCM进行升级后，故障指示灯恢复正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p58:e1.  
- **has_symptom**: 一辆2007年款广州本田雅阁2.4L轿车行车中充电指示灯突然亮起；在修配厂被判定为发电机电压调节器损坏并加装了外置式外搭铁电压调节器，试车正常，但行驶不久发动机突然熄火；检查发现给ECM/PCM供电的一个7.5A熔丝烧断，换用仅有的15A熔丝后一开点火开关该熔丝立即烧断，车辆无法起动。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p58:e2.  
- **has_finding**: 检查确认发电机电压调节器已被烧坏：其安装位置距发动机排气管太近，散热困难加上排气管高温，导致内部磁场晶体管击穿短路，磁场失控使发电机输出电压异常升高。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p58:e2.  
- **has_finding**: 拆解ECM/PCM检测，发现其电源稳压二极管已被击穿短路。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p58:e2.  
- **has_outcome**: 对电压调节器修理后，更换被击穿的电源稳压二极管，装复电脑并重新更换7.5A熔丝，试车一切正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p58:e2.  
- **has_symptom**: 一辆2008年款广州本田雅阁2.0L轿车仅行驶4500km就出现发动机故障指示灯点亮、加速性能不良；熄火后再次起动车辆恢复正常，行驶一段时间后故障指示灯再次点亮。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p58:e3.  
- **has_diagnosis_step**: 使用HDS读取故障码，得P0351：1号气缸点火线圈电路故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p58:e3.  
- **may_indicate**: 书中分析产生P0351的可能原因之一：点火线圈控制线断路。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p58:e3.  
- **may_indicate**: 书中分析产生P0351的可能原因之一：搭铁线断路或短路。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p58:e3.  
- **may_indicate**: 书中分析产生P0351的可能原因之一：电源线断路。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p58:e3.  
- **may_indicate**: 书中分析产生P0351的可能原因之一：点火线圈搭铁线断路。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p58:e3.  
- **may_indicate**: 书中分析产生P0351的可能原因之一：ECM/PCM内部电路故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p58:e3.  
- **may_indicate**: 书中分析产生P0351的可能原因之一：点火开关电路故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p58:e3.  
- **has_diagnosis_step**: 对书中列出的6项可能原因分别检查，各项均正常；根据以往经验更换1缸点火线圈及火花塞并试车，故障指示灯未点亮。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p59:e1.  
- **has_diagnosis_step**: 交车次日故障复发；查看2008年款雅阁维修手册按其步骤排查，先记录定格数据及车载快摄数据再用HDS清除故障码；复查无任何DTC，说明是间歇性故障、此时系统正常，应检查点火线圈和ECM/PCM是否连接不良或端子松动。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p59:e1.  
- **has_finding**: 起动发动机通过数据列表观察各缸失火情况，1缸全部失火数达29次，明显多于其他气缸且运行中不断失火；将1缸点火线圈插头稍用力拉一下，1缸立即连续失火，用力按紧插头失火消失，由此判断是该插头连接不良造成1缸失火；当1缸失火次数超过规定次数后故障指示灯点亮、1缸停止工作，所以灯亮后车辆加速无力。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p59:e1.  
- **has_outcome**: 将1缸点火线圈插头的每个插脚都拔出，重新钳紧后装回；起动车辆再次轻拉该插头，通过HDS未再发现异常失火，故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p59:e1.  
- **has_note**: 维修小结①：对于带有故障码的车辆，应当按照维修手册的步骤进行故障排查。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p59:e1.  
- **has_note**: 维修小结②：维修完成后应在与故障码产生时相似的行驶条件下试车，以确认故障已排除；定格数据记录了故障码产生时车辆的行驶状态，因此保存定格数据非常重要。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p59:e1.  
- **has_note**: 维修小结③：HDS数据列表中包含失火参数的信息，掌握失火判定方法非常重要。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p59:e1.  
- **has_symptom**: 一辆2008年款广州本田雅阁2.0L轿车（配置R20A3发动机）出现MIL（故障指示灯）异常亮起。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p59:e2.  
- **has_diagnosis_step**: 用HDS读取发动机故障码，显示DTC P0563：ECM/PCM电源电路电压故障；用HDS清除DTC后重新检查仍出现P0563，说明系统确实存在故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p59:e2.  
- **has_diagnosis_step**: 查看ECM/PCM电路图，对ECM/PCM供电端子A6及PGM-FI主继电器1进行检查：将蓄电池正极接至继电器4号端子、负极接3号端子时，用万用表测得1号与2号端子之间导通；但断开正极线后1号与2号端子之间仍然导通，说明PGM-FI主继电器1工作不正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p59:e2.  
- **has_finding**: 打开该PGM-FI主继电器1，发现其内部有烧结现象。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p59:e2.  
- **has_outcome**: 重新更换PGM-FI主继电器1并清除故障码后，指示灯恢复正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p59:e2.  
- **has_symptom**: 一辆2007年款广州本田雅阁2.4L轿车，车主反映怠速过高；在4S店做了发动机免拆清洗后怠速恢复正常，但要转动2～3次点火开关才能正常起动。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p61:e1.  
- **has_diagnosis_step**: 拆下火花塞检查技术状况未发现异常；连接燃油压力表，打开点火开关起动车辆并把发动机转速提高到3500r/min，此时油压为360kPa，说明工作油压正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p61:e1.  
- **has_finding**: 关闭点火开关后发现燃油保持压力下降，2min内燃油压力降到250kPa，说明燃油泄压严重；根据维修经验判断一般为燃油压力调节器损坏，建议车主进行油路保养。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p61:e1.  
- **has_outcome**: 拆下电动燃油泵总成，更换汽油油泵滤网、汽油滤清器和油压调节阀后装回试车，首次起动发动机即能马上起动；路试加速性能良好，故障彻底排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p61:e1.  
- **has_symptom**: 一辆2007年款广州本田雅阁2.4L轿车（配置K24A4发动机，行驶里程11.2万km）在行驶过程中突然熄火，且熄火后起动困难。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p61:e2.  
- **has_diagnosis_step**: 拆检火花塞无异常；检查高压火发现时有时无，说明点火系统工作异常；起动发动机用燃油压力表测得工作油压约310kPa，为正常状态；拆下节气门体未发现积炭；关闭点火开关断开喷油器插头，测得喷油器工作电压与点火系统一样呈间歇性工作。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p61:e2.  
- **has_finding**: 查找电路图，根据故障共同点同时出现在点火系统和油路上的情况并结合维修经验检查，发现搭铁线端G101未安装到位。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p61:e2.  
- **has_outcome**: 重新安装搭铁线后，发动机起动正常，故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p61:e2.  
- **has_note**: 书中把起动困难的故障分为几类来处理：查故障时既离不开维修资料，也要靠平时积累的诊断经验。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p61:e2.  
- **has_symptom**: 一辆2007年款广州本田雅阁2.4L轿车（配置K24A4发动机）行驶8.5万km后，发动机动力性越来越差、急加速无力，并且冷车时起动困难、怠速发抖。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p61:e3.  
- **has_diagnosis_step**: 用HDS读取发动机故障码无任何显示；把燃油压力表接入管路，起动发动机时燃油压力为340kPa，在规定技术标准内；发动机运转时用手指触摸各喷油器均有振动感，说明喷油器工作正常；拆检火花塞为原厂铂金火花塞，间隙1.0mm，符合标准。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p61:e3.  
- **has_finding**: 征求车主同意后对发动机进行油电路清洗，拆下喷油器时发现其中2个喷油器旁边附有胶状物质，说明喷油器存在堵塞故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p61:e3.  
- **has_diagnosis_step**: 用超声波清洗机把 4 个喷油器洗净后，喷油量和雾化都已恢复正常；随后清洗并装复节气门体，再用 HDS 完成发动机怠速匹配。（本案例在本页末尾截断，后续内容在下一页）  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p61:e3.  
- **has_note**: 书中将发动机起动困难分为曲轴不能转动或转动很慢、曲轴转动正常但不能起动两大类，并分别给出诊断流程（图3-1、图3-2，流程图内部文字本次无法读取）。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p59:e3.  
- **has_diagnosis_step**: 案例3第7步：把节气门体清洗装复，随后用HDS完成发动机怠速匹配。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p62:e1.  
- **has_diagnosis_step**: 案例3第8步：打开起动开关后发动机能正常起动，怠速运转正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p62:e1.  
- **has_diagnosis_step**: 案例3第9步：路试时车辆加速正常、动力性增强，故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p62:e1.  
- **has_finding**: 案例3维修小结判定的故障原因：喷油器内积存异物使其雾化变差，导致发动机加速不正常；清洗后雾化恢复良好。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p62:e1.  
- **has_outcome**: 案例3处理结果：清洗节气门体并用HDS怠速匹配后，发动机起动、怠速与路试加速均正常，故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p62:e1.  
- **has_note**: 案例3维修小结技术要点：喷油器内部积存的异物会使雾化不良，造成发动机加速不正常；清洗后雾化转好，故障即可排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p62:e1.  
- **has_symptom**: 案例4故障现象：2008年款广州本田雅阁2.4L（K24Z2发动机）在车库停放3天后无法起动，接外接蓄电池则能起动。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p62:e2.  
- **has_diagnosis_step**: 案例4第1步：根据故障特点，先诊断为蓄电池电量不足。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p62:e2.  
- **has_diagnosis_step**: 案例4第2步：用万用表测得蓄电池电压10.5V，说明电量过低，致使发动机无法起动。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p62:e2.  
- **has_diagnosis_step**: 案例4第3步：发动机起动后测得发电机发电量在13.5～14.5V之间，发电正常，因而指向蓄电池本身有故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p62:e2.  
- **has_diagnosis_step**: 案例4第4步：对蓄电池测试结果为正常状态，询问得知车主刚在4S店换过蓄电池，书中据此判定存在漏电。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p62:e2.  
- **has_diagnosis_step**: 案例4第5步：拆下蓄电池负极电缆，把万用表串联在负极上测得电流200mA（正常约60mA），明显偏大，确认蓄电池在漏电。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p62:e2.  
- **has_diagnosis_step**: 案例4第6步：采用逐个拔仪表熔丝的方法查漏电，拔到前照灯熔丝时电流恢复正ade常，说明前照灯控制线路存在短路，导致蓄电池亏电。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p62:e2.  
- **has_diagnosis_step**: 案例4第7步：拆检左前照灯插头，发现该插头被更换过且包扎胶布已经脱开，判断此处存在短路故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p62:e2.  
- **has_diagnosis_step**: 案例4第8步：把该插头重新连接后，检查电流在规定范围内，故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p62:e2.  
- **has_finding**: 案例4书中判定的漏电点：左前照灯插头处短路——该插头曾更换且胶布脱开，拔下前照灯熔丝后漏电电流即恢复正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p62:e2.  
- **has_outcome**: 案例4处理结果：重新连接左前照灯插头后，电流回到规定范围内，故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p62:e2.  
- **has_symptom**: 案例5故障现象：2008年款广州本田雅阁2.0L（R20A3发动机）行驶4.6万km后出现不能起动；维修人员确认燃油箱内有油，打开点火开关能听到油泵运转的声音。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p62:e3.  
- **has_diagnosis_step**: 案例5第1步：依据故障现象（能听到油泵工作声），判断油泵控制线路正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p62:e3.  
- **has_diagnosis_step**: 案例5第2步：把燃油压力表接入油路测得油压180kPa，低于标准值380～430kPa；按经验先查燃油管路，未见压扁或折弯。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p62:e3.  
- **has_diagnosis_step**: 案例5第3步：拆下燃油泵总成后仔细检查，发现油泵过滤器内有泥沙并附着在油泵滤网上，判定滤网堵塞。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p62:e3.  
- **has_diagnosis_step**: 案例5第4步：更换油泵滤网，抽出多余汽油并清理油箱内泥沙后重新加注，发动机正常起动，实测油压340kPa回到标准技术范围，故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p62:e3.  
- **has_finding**: 案例5书中判定的故障原因：燃油泵滤网被泥沙堵塞，导致油压偏低、发动机不能起动。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p62:e3.  
- **has_outcome**: 案例5处理结果：更换油泵滤网并清理油箱后，发动机正常起动，油压340kPa处于标准范围，故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p62:e3.  
- **has_note**: 案例5维修小结技术要点：该车曾出现没油情况，车主用未清洁的油桶在加油站买油后自行加入油箱，当时就有异物随油进入；本故障由此引起，维修过程中了解车主用车状况对排故非常重要。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p62:e3.  
- **has_symptom**: 案例6故障现象：2007年款广州本田雅阁2.4L（K24A4发动机）行驶里程超过11万km，发动机熄火后再也无法起动。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p63:e1.  
- **has_diagnosis_step**: 案例6第1步：根据症状判断，熄火后无法起动一般为油路或点火系统故障；打开点火开关至ON（Ⅱ）位置测得油压370kPa，压力正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p63:e1.  
- **has_diagnosis_step**: 案例6第2步：检查发动机点火系统时发现无高压火花，判断点火系统存在故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p63:e1.  
- **has_diagnosis_step**: 案例6第3步：打开点火开关，用试灯检查点火线圈插头1号端子，试灯不亮，判断点火系统供电线路有故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p63:e1.  
- **has_diagnosis_step**: 案例6第4步：检查仪表熔丝盒下方的2号（15A）熔丝完好；拆下点火线圈测试，发现点火线圈继电器存在故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p63:e1.  
- **has_diagnosis_step**: 案例6第5步：更换点火线圈继电器后起动发动机，有着车的征兆，但仍然无法起动。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p63:e1.  
- **has_diagnosis_step**: 案例6第6步：用HDS读取发动机故障码，显示DTC P0335，内容为CKP传感器无信号。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p63:e1.  
- **has_diagnosis_step**: 案例6第7步：把点火开关关闭至OFF位置，断开CKP传感器的3芯插头。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p63:e1.  
- **has_diagnosis_step**: 案例6第8步：点火开关转至ON（Ⅱ），参照图3-3分别测量CKP传感器3芯插头：1号端子与车身搭铁间为蓄电池电压，2号端子与车身搭铁间为5V，1号与3号端子间为蓄电池电压；说明传感器线路正常，故障在传感器内部。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p63:e1.  
- **has_diagnosis_step**: 案例6第9步：更换CKP传感器并用HDS清除故障码、重新设置ECM/PCM后，发动机正常起动，故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p63:e1.  
- **has_finding**: 案例6的HDS诊断发现：读取到故障码P0335（CKP传感器无信号），检查方向据此指向CKP传感器及其线路。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p63:e1.  
- **has_finding**: 案例6书中判定的故障原因：CKP传感器内部故障——其3芯插头各端子电压测量均正常，说明外部线路无问题。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p63:e1.  
- **has_finding**: 案例6排查中的中间发现：点火线圈继电器存在故障；更换后发动机有着车征兆但仍无法起动，故非最终故障点。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p63:e1.  
- **has_outcome**: 案例6处理结果：更换CKP传感器并用HDS清除故障码、重新设置ECM/PCM后，发动机正常起动，故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p63:e1.  
- **has_note**: 案例6维修小结技术要点：排除故障前应先准备好对应车型的维修资料，以便维修过程中随时查找，从而提高排故效率。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p63:e1.  
- **has_symptom**: 案例7故障现象：2008年款广州本田雅阁3.5L（J35Z2发动机）行驶3.2万km，行驶中发动机自动熄火；熄火后起动车辆行驶一段时间又自行熄火，此后无法起动，车主向4S店求援。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p63:e2.  
- **has_diagnosis_step**: 案例7第1步：维修人员接到急救任务到场后，先用万用表测得蓄电池电压12.5V，属正常工作电压。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p63:e2.  
- **has_diagnosis_step**: 案例7第2步：用HDS读取发动机故障码没有显示；检查各线路插头连接情况，未见脱落或断路。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p63:e2.  
- **has_diagnosis_step**: 案例7第3步：拔下点火线圈插头，用万用表测得插头1号端子为蓄电池电压，说明点火线圈供电正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p63:e2.  
- **has_diagnosis_step**: 案例7第4步：对发动机做跳火检查，有高压火花且火花较强，排除点火系统无火的可能；书中特别提示跳火时需谨慎操作，防止产生其他故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p63:e2.  
- **has_diagnosis_step**: 案例7第5步：点火系统正常、读故障码又无显示，按维修经验此类故障一般在油路，应重点检查燃油系统。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p63:e2.  
- **has_diagnosis_step**: 案例7第6步：关闭点火开关，拆下燃油泵接线插头后再打开点火开关，测得燃油泵供电电压为0V，判断燃油泵控制线路存在断路故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p64:e1.  
- **has_diagnosis_step**: 案例7第7步：拆下燃油泵继电器（见图3-4），用一根跨接线把PGM-FI主继电器2（燃油泵）的4芯插头1号端子与2号端子短接，重新测得燃油泵接线端电压为11.8V，说明燃油泵继电器有故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p64:e1.  
- **has_diagnosis_step**: 案例7第8步：维修人员未随身携带继电器无法更换，于是打开燃油泵继电器，发现内部触点锈蚀；清除氧化物后发动机能正常起动，故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p64:e1.  
- **has_finding**: 案例7书中判定的故障原因：燃油泵继电器（PGM-FI主继电器2）内部触点锈蚀；短接其4芯插头1、2号端子后燃油泵端电压恢复到11.8V，证实继电器故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p64:e1.  
- **has_outcome**: 案例7处理结果：清除燃油泵继电器触点上的氧化物后，发动机能正常起动，故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p64:e1.  
- **has_symptom**: 案例8故障现象：2008年款广州本田雅阁2.4L（K24Z2发动机）行驶7.9万km后，点火开关打到起动位置时发动机无法正常起动，有时要打几次起动机才能着车，起动后也经常熄火；已在维修厂检修数日仍未排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p64:e2.  
- **has_diagnosis_step**: 案例8第1步：先后检查油压、火花塞与点火火花，均未见异常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p64:e2.  
- **has_diagnosis_step**: 案例8第2步：读取发动机故障码，没有任何显示。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p64:e2.  
- **has_diagnosis_step**: 案例8第3步：怀疑气缸压缩比过低，实测气缸压力约900kPa，没有过低的表现。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p64:e2.  
- **has_diagnosis_step**: 案例8第4步：考虑可能点火性能不佳，将4个点火线圈全部更换后故障情况有所减轻，但依然出现，判断故障根源不在点火线圈。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p64:e2.  
- **has_diagnosis_step**: 案例8第5步：把另一辆车的燃油泵总成拆来替换后，点火开关置于起动档时发动机立即起动。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p64:e2.  
- **has_diagnosis_step**: 案例8第6步：路试加速良好且不再出现自动熄火，故障点找到；最后更换新的燃油泵，故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p64:e2.  
- **has_finding**: 案例8书中判定的故障点：燃油泵内部故障——替换燃油泵总成后故障消失；维修小结指出车主未定期更换汽油滤清器，沙粒进入燃油泵内部加速了内部零件磨损。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p64:e2.  
- **has_outcome**: 案例8处理结果：更换新的燃油泵后，发动机起动正常、路试加速良好且不再熄火，故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p64:e2.  
- **has_note**: 案例8维修小结技术要点：车主保养意识不足，汽油滤清器没有按期更换，沙粒于是进入燃油泵内部，加速泵内零件磨损，最终引发本故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p64:e2.  
- **has_symptom**: 案例9故障现象：2008年款广州本田雅阁2.4L行驶6.5万km，车主将车停放车库，第二天车辆无法起动。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p64:e3.  
- **has_diagnosis_step**: 案例9第1步：先检查蓄电池电压，测得12.2V，属正常状态。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p64:e3.  
- **has_diagnosis_step**: 案例9第2步：把点火开关置于起动档，起动机运转、发动机曲轴也运转，但发动机就是无法起动。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p64:e3.  
- **has_diagnosis_step**: 案例9第3步：用HDS进入防起动系统检查，未发现可疑情况；读取故障码显示DTC P0133，即A/F传感器（传感器1）响应故障、反应迟缓。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p64:e3.  
- **has_diagnosis_step**: 案例9第4步：书中分析该A/F传感器并非点火起动的决定信号，不至于影响发动机正常起动，故障应由其他原因引起；对发动机做常规检查，各插头无松动，蓄电池、起动机搭铁均无异常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p64:e3.  
- **has_diagnosis_step**: 案例9第5步：再次起动发动机，偶尔能起动，但怠速不稳、抖动严重，很快又熄火，且排出的气体有严重刺激性气味。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p64:e3.  
- **has_diagnosis_step**: 案例9第6步：根据以往维修经验和排气特点，并结合故障码所示A/F传感器反应迟缓的情况，怀疑三元催化转化器存在故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p64:e3.  
- **has_diagnosis_step**: 案例9第7步：把三元催化转化器拆下后发动机能正常起动，但排出较多黑炭，说明排气系统存在堵塞。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p65:e1.  
- **has_diagnosis_step**: 案例9第8步：检查三元催化转化器，内部出现较多烧结的硬物，因无法维修而更换总成，同时拆掉车主在排气管尾部自行加装的排气保护器。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p65:e1.  
- **has_diagnosis_step**: 案例9第9步：用HDS清除发动机故障码后起动发动机，读取A/F传感器数据流显示正常，故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p65:e1.  
- **has_finding**: 案例9的HDS诊断发现：读取到故障码P0133（A/F传感器（传感器1）响应迟缓）；书中认为该传感器不是起动的决定信号，故障另有原因。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p64:e3.  
- **has_finding**: 案例9书中判定的故障原因：三元催化转化器被烧结硬物堵塞——拆下后发动机可正常起动；诱因是车主在排气管尾部自行加装排气保护器，日久导致排气不畅。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p65:e1.  
- **has_outcome**: 案例9处理结果：更换三元催化转化器总成、拆除车主自行加装的排气保护器并用HDS清码后，A/F传感器数据流正常，故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p65:e1.  
- **has_note**: 案例9维修小结技术要点：车主在汽车排气管后面加装排气附件，时间一长导致排气不畅，引起三元催化转化器堵塞；使用车辆时尽量不要随意加装其他附件，以免引发故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p65:e1.  
- **has_symptom**: 案例10故障现象：2014年款广州本田雅阁2.4L轿车行驶1200km，发动机起动困难且起动后容易熄火。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p65:e2.  
- **has_diagnosis_step**: 案例10第1步：先用HDS读取故障码，没有任何故障码显示。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p65:e2.  
- **has_diagnosis_step**: 案例10第2步：检查发动机防盗锁止系统，允许正常使用（见图3-5）。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p65:e2.  
- **has_diagnosis_step**: 案例10第3步：起动发动机时用HDS检测到MAP传感器真空数值偏高——点火开关在Ⅱ档时MAP为4.25V（正常为3V），起动时为2.96V（正常为1.27V），说明MAP传感器或其电路可能存在故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p65:e2.  
- **has_diagnosis_step**: 案例10第4步：断开MAP传感器插接器，点火开关置Ⅱ档，测得线束侧2号与3号端子电压分别为5V、5V，1号端子对搭铁导通；说明传感器电路没有故障，最可能的故障件为MAP传感器本身。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p65:e2.  
- **has_diagnosis_step**: 案例10第5步：更换MAP传感器后，故障彻底排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p66:e1.  
- **has_finding**: 案例10书中判定的故障件：MAP传感器本身——线束侧各端子电压与搭铁导通均正常，而传感器信号电压（Ⅱ档4.25V、起动时2.96V）明显高于正常值（3V、1.27V）。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p65:e2, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p66:e1.  
- **has_outcome**: 案例10处理结果：更换MAP传感器后，故障彻底排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p66:e1.  
- **has_symptom**: 实例1故障现象：2008年款广州本田雅阁2.0L轿车（R20A3发动机）曾发生碰撞事故，发动机舱受损严重；因需钣金喷漆而把发动机整体拆到车外，完工装复后发动机不能起动。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p66:e2.  
- **has_diagnosis_step**: 实例1第1步：先利用火花塞做跳火实验，发现该车不能跳火。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p66:e2.  
- **has_diagnosis_step**: 实例1第2步：检查喷油器的工作电压与电阻均正常，但打开点火开关的瞬间燃油泵不能运转；查看电路图，9号（20A）熔丝正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p66:e2.  
- **has_diagnosis_step**: 实例1第3步：检查曲轴后端（即飞轮侧）的曲轴位置传感器，发现有裂痕的迹象；于是更换CKP传感器和点火线圈，还是不能起动。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p66:e2.  
- **has_diagnosis_step**: 实例1第4步：用 HDS 本田专用检测仪读出 P0335（曲轴位置（CKP）传感器无信号）和 P0365（凸轮轴位置（CMP）传感器无信号），说明两只传感器及其线路异常，它们都装在曲轴后端的后面。对传感器单体示波线圈分别做导通实验，实测电阻均为无穷大；可是把凸轮轴位置传感器和曲轴位置传感器都换掉以后，发动机依旧无法起动。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p66:e2.  
- **has_diagnosis_step**: 实例1第5步：清除故障码后，利用电控自诊系统进一步查看故障情况。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p66:e2.  
- **has_diagnosis_step**: 实例1第6步：用 SCS 短接连线接到维修诊断插头上，该插头在轿车内驾驶人侧仪表板下面，再把点火开关转到 ON；读出来的故障码仍是 P0335 和 P0365。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p67:e1.  
- **has_diagnosis_step**: 实例1第7步：检查燃油喷射系统的ECM/PCM电源和搭铁情况，未发现异常；测量两个传感器的线路均为正常状态。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p67:e1.  
- **has_diagnosis_step**: 实例1第8步：接上示波器，分别查看凸轮轴位置传感器与曲轴位置传感器输出的信号波形。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p67:e1.  
- **has_diagnosis_step**: 实例1第9步：让起动机带着发动机转起来，示波器上看不到传感器输出的电压波形。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p67:e1.  
- **has_diagnosis_step**: 实例1第10步：该传感器刚更换、故障可能性不大，实测传感器电阻值在规定使用的基准值范围内，安装状态也没有松动；判断故障可能存在于CKP传感器脉冲板。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p67:e1.  
- **has_diagnosis_step**: 实例1第11步：拆下曲轴检查 CKP 传感器脉冲板，发现板上有裂痕。书中说明，曲轴扭转会使正时带一侧的曲轴脉冲发生器产生更多检测错误；曲轴位置传感器通常的空气间隙应为 0.2～0.5mm，间隙不合适就难以引起磁力线变化，所以没有输出信号电压。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p67:e1.  
- **has_diagnosis_step**: 实例1第12步：如图3-7所示重新更换脉冲板，然后按标准力矩拧紧CKP传感器脉冲板的曲轴带轮固定螺栓。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p67:e1.  
- **has_diagnosis_step**: 实例1第13步：把点火开关转到起动位置，发动机立刻着车，故障彻底排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p67:e1.  
- **has_finding**: 实例1的HDS诊断发现：读取到故障码P0335（CKP传感器无信号）。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p66:e2.  
- **has_finding**: 实例1的HDS诊断发现：同时读取到故障码P0365（CMP传感器无信号），与P0335一起指向两个传感器及其线路异常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p66:e2.  
- **has_finding**: 实例1排查中的中间处理：CMP传感器与CKP传感器的单体示波线圈实测电阻为无穷大，予以更换，但发动机仍不能着车，故非最终故障点。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p66:e2.  
- **has_finding**: 实例1书中判定的故障根源：CKP传感器脉冲板有裂痕——脉冲板受损使传感器空气间隙偏离0.2～0.5mm的正常范围，磁力线变化不足，传感器无输出信号电压。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p67:e1.  
- **has_outcome**: 实例1处理结果：重新更换CKP传感器脉冲板并按标准力矩拧紧曲轴带轮固定螺栓后，发动机立刻着车，故障彻底排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p67:e1.  
- **has_symptom**: 实例2故障现象：2008年款广州本田雅阁2.0L轿车行驶1.1万km，在高速公路正常行驶时发动机故障灯突然点亮，随后加速踏板不起作用；待车辆停稳后重新起动，车辆无法正常起动。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p67:e2.  
- **has_diagnosis_step**: 实例2第1步：打开点火开关，发现发动机故障灯能正常熄灭；尝试起动车辆，不能正常起动。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p67:e2.  
- **has_diagnosis_step**: 实例2第2步：拆卸4个火花塞检查，发现4个火花塞全被汽油淹死。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p67:e2.  
- **has_diagnosis_step**: 实例2第3步：清洁4个气缸及火花塞后装复试车，车辆可以勉强起动，但发动机怠速运转不稳、抖动得很厉害，且发动机故障灯点亮；此时踩下加速踏板，故障灯闪烁，发动机转速没有提升。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p67:e2.  
- **has_diagnosis_step**: 实例2第4步：接上 HDS 读故障码并看数据流，1 缸的失火次数明显偏高，说明 1 缸工作不良。书中列举的可能原因有缸压过低、点火线圈故障、火花塞故障、喷油器故障、燃油品质不良以及相关线路故障等；火花塞先前已经拆检且没发现问题，所以先把它的可能排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p67:e2.  
- **has_diagnosis_step**: 实例2第5步：对 4 个点火线圈做跳火试验，各缸点火都良好，因此可以先把点火线圈出问题的可能排除掉。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p67:e2.  
- **has_diagnosis_step**: 实例2第6步：将1缸喷油器与2缸喷油器互换后试车，故障码还是指示1缸失火，说明1缸喷油器也没有问题。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p67:e2.  
- **has_diagnosis_step**: 实例2第7步：用燃油系统清洗剂代替汽油进行着火实验，发现故障依旧。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p67:e2.  
- **has_diagnosis_step**: 实例2第8步：查阅电路图得知，点火开关转至ON（Ⅱ）位置时PGM-FI主继电器1通电，把蓄电池电源提供给ECM/PCM、喷油器和PGM-FI主继电器2；实测1缸喷油器2针插接器的1号黄/黑导线电压为12V（正常），而2号棕色线与搭铁之间电阻小于1Ω，即该线已经搭铁，说明1缸喷油器在点火开关打开时就开始喷油；同时测其余3个缸，1号黄/黑导线均为蓄电池电压、2号导线均不搭铁，据此判断1缸喷油器的2号棕色线与搭铁之间短路。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p67:e2.  
- **has_finding**: 实例2在本章范围内的判定：1缸喷油器的2号棕色导线与搭铁之间短路，导致点火开关打开时该喷油器即开始喷油。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p67:e2.  
- **has_finding**: 不着车故障案例步骤8的测量结论：1缸喷油器2针插头2号棕色线电阻小于1Ω，即点火开关打开时该线已搭铁、1缸喷油器随即开始喷油；其余三缸1号黄/黑导线为蓄电池电压且2号导线均不搭铁，由此判定1缸喷油器2号棕色线对搭铁短路。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p68:e1.  
- **has_diagnosis_step**: 不着车故障案例第9步：测量1缸喷油器2芯插头2号端子与ECM/PCM的C5端子之间的电阻，结果小于1Ω，说明这段导线既无断路也无短路。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p68:e1.  
- **has_diagnosis_step**: 不着车故障案例第10步：换用一块运行良好的ECM/PCM做替换检查，故障现象消失，数据流观察一切正常，路试中故障再未出现。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p68:e1.  
- **has_outcome**: 不着车故障案例第11步（最终处理）：更换ECM/PCM，用HDS重新匹配后着车，故障彻底排除；即经替换法确认故障在ECM/PCM本体（书中未进一步说明其内部损坏形式）。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p68:e1.  
- **has_symptom**: 一辆2007年款广州本田雅阁2.4L轿车出现发动机怠速抖动、排气管伴有突突声的故障现象。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p70:e1.  
- **has_diagnosis_step**: 该案例检查步骤1-3：先更换火花塞并测量缸压，结果正常；点火正时与喷油器检查均正常；燃油压力在标准范围内但故障依旧。书中指出排气管的突突声说明有一个或多个气缸工作不良、燃烧不完全。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p70:e1.  
- **has_finding**: 该案例第4步：发动机工作时做断缸试验，发现第1缸基本不工作；拔下第4缸点火线圈时发动机怠速反而升高且运转平稳。第1缸高压火花正常，缸压实测1100kPa，在标准范围内。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p70:e1.  
- **has_diagnosis_step**: 该案例第5步：检查第1缸喷油器的雾化情况也正常；该缸工作的三个基本条件（点火、缸压、喷油雾化）均已具备，但该缸仍不工作，诊断一度陷入僵局。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p70:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p71:e1.  
- **has_finding**: 该案例第6步：检查真空管路，怠速状态下对EGR阀施加真空时发动机转速毫无变化；拆下EGR阀后发现阀未完全关闭，施加真空时阀芯不动作，EGR阀卡死在开启位置。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p71:e1.  
- **has_outcome**: 该案例第7步（处理结果）：将EGR阀清洁处理后装复试车，故障彻底排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p71:e1.  
- **has_note**: 维修小结①：EGR阀关闭不严使怠速时废气进入进气歧管，导致发动机怠速抖动、排气管出现突突声。书中给出的该车废气再循环路径为：废气经气缸盖通道、EGR阀接口1、EGR阀、EGR阀接口2、进气歧管通道、各气缸废气通道，最终进入各个气缸。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p71:e1.  
- **has_note**: 维修小结②：怠速时发动机转速不高、各缸进气行程吸力较小，废气到达进气歧管通道后虽先到第4缸废气通道，但因惯性只有少部分进入第1缸，导致1缸工作极不稳定而其他缸基本正常；拔下第4缸点火线圈后，4缸未燃烧的混合气经废气通道进入各气缸（含1缸），1缸进入的混合气相对增多，因此发动机转速升高、怠速变平稳。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p71:e1.  
- **has_symptom**: 一辆2007年款广州本田雅阁2.4L轿车，故障表现为起动后怠速抖动剧烈、个别时候会熄火，但中高速行驶时运转正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p71:e2.  
- **has_diagnosis_step**: 该案例检查：用HDS读取故障码无显示；检查火花塞及点火线路未发现问题；检查真空管路未发现泄漏，再用真空表检测活性炭罐系统，其真空度也在正常范围。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p71:e2.  
- **has_finding**: 该案例第3步：清洗节气门体和怠速电动机后怠速依然抖动，燃油系统油压测量正常；用超声波清洗喷油器并做雾化测试，发现其中2个喷油器雾化不正常，更换后起动检查故障并未排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p71:e2.  
- **has_diagnosis_step**: 该案例第5步：检查EGR位置传感器和EGR电磁阀，其中EGR位置传感器检查结果正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p71:e2.  
- **has_finding**: 该案例第5步：对EGR电磁阀进行测试，发现其卡死在全开的位置。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p71:e2.  
- **has_outcome**: 该案例第6步（处理结果）：更换EGR电磁阀后试车，故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p71:e2.  
- **has_symptom**: 一辆2005年款广州本田雅阁2.4L轿车，在开空调时挂入D位会出现车身共振并且怠速偏低的故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p71:e3.  
- **has_diagnosis_step**: 该案例第1步：做发动机基本检查，清洗进气道、节气门和怠速电动机并装好后，怠速有所好转，但抖动依然存在。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p71:e3.  
- **has_finding**: 该案例第2步：检查发现自动变速器下支架变形并与车架靠在一起，且散热器松旷；将支架与车架分离并把散热器固定后试车，共振稍有好转但故障仍未消除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p71:e3.  
- **has_finding**: 该案例第3步：最后检查火花塞，发现其间隙过大。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p71:e3.  
- **has_outcome**: 该案例处理结果：更换4个火花塞后试车，车身共振消除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p71:e3.  
- **has_symptom**: 一辆2007年款广州本田雅阁2.4L轿车（行驶里程11.3万km），有时怠速不稳并有起步矬车现象；多数情况下发动机转速约800r/min，怠速升高前无任何征兆，持续几次后自行恢复，有时持续约10min。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p71:e4, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p72:e1.  
- **has_diagnosis_step**: 该案例第2步：用本田原厂专用检测仪HDS现场检测，无故障码，于是进行数据流的动态数据检测。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p72:e1.  
- **has_finding**: 该案例第3步：通过HDS快摄功能获取怠速阀、转速与节气门参数的线性数据图，电子游标处读数为发动机转速1803r/min、怠速阀IAC指令2%、节气门传感器TP 0.51V、相对TP为0。TP值在正常范围（0.49~0.51V）内，而转速明显高于怠速值（800±50）r/min，IAC指令（2%）又低于怠速时的指令值（4%），说明发动机控制单元已在控制怠速电动机减小开度来降低转速，但转速仍高于正常怠速；书中判断造成这种情况的原因可能是怠速电动机内部积炭较多使其发卡。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p72:e1.  
- **has_diagnosis_step**: 该案例第4-5步：对节气门体进行清洗并匹配后试车，故障依旧；再对节气门体做替换试验，故障仍然依旧。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p72:e1.  
- **has_finding**: 该案例第6步：再次仔细检查时发现怠速电动机的接线柱上有绿色锈蚀物，于是断定是该插接器接触不良，导致发动机控制单元发给怠速电动机的指令出现偏差，使怠速转速自动升高。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p72:e1.  
- **has_outcome**: 该案例处理结果：更换怠速电动机插接器后，故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p72:e1.  
- **has_symptom**: 一辆2008年款广州本田雅阁2.0L轿车（配R20A3发动机），行驶4万km后出现发动机怠速抖动，且当发动机转速表失效时故障指示灯点亮。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p72:e2.  
- **has_diagnosis_step**: 该案例第1步：用HDS读取发动机故障码，显示DTC P0141，即副HO2S（S2）加热器电路故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p72:e2.  
- **has_finding**: 该案例第2步：断开副HO2S（S2）的4芯插头（书中图3-12示检测位置），测3号与4号端子间电阻为15Ω，大于标准值5.4~7.3Ω；将点火开关置于ON(II)，测3号与4号端子间电压为蓄电池电压；检查ECM/PCM插头B4端子与车身搭铁线路未见异常，由此说明故障在副氧传感器加热器内部。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p72:e2.  
- **has_outcome**: 该案例第3步：更换副HO2S（S2）并清除故障码后试车，发动机抖动消失，转速表恢复正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p72:e2.  
- **has_finding**: 该案例第4-6步：车辆行驶在颠簸路面时故障灯再次点亮，读取故障码为P0138，即后氧传感器信号电压过高故障；因故障在振动时出现，书中判断线路存在接触不良；随后置点火开关ON(II)、清除DTC并起动发动机保持怠速，用HDS查看数据流显示HO2S（S2）电压正常，说明为间歇性故障、系统本身正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p72:e2.  
- **has_finding**: 该案例第7步：检查ECM/PCM插头时发现连接松动。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p72:e2.  
- **has_outcome**: 该案例处理结果：将ECM/PCM插头重新拔出并连接后试车，故障现象不再出现，故障已排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p72:e2.  
- **has_symptom**: 一辆2008年款广州本田雅阁2.4L轿车，行驶5.3万km后出现发动机怠速抖动厉害、容易熄火的故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p73:e1.  
- **has_diagnosis_step**: 该案例第1-2步：用HDS读取故障码，无故障码显示；检查火花塞、点火线路以及各种传感器的连接插头，均未发现问题。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p73:e1.  
- **has_diagnosis_step**: 该案例第3步：测量系统油压正常，清洗喷油器后故障仍然无法排除。此为本章页段内该案例的最后一步，后续检查与结论在下一章页段。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p73:e1.  
- **has_diagnosis_step**: 案例1（发动机容易熄火故障）第4步：检查真空管路没有泄漏，活性炭罐系统的真空度用真空表测量也正常，EGR位置传感器和EGR电磁阀均处于正常状态。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p74:e1.  
- **has_diagnosis_step**: 案例1第5步：通过HDS检测发动机数据流，发现无负荷状态怠速与开空调时怠速的转速差别不明显，据此判断节气门体控制不灵敏；用良好的节气门体替换试车，故障症状消失。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p74:e1.  
- **has_outcome**: 案例1第6步（处理结果）：更换节气门体并做匹配，故障被彻底排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p74:e1.  
- **has_finding**: 案例1的故障点判定为节气门体（控制不灵敏），更换并匹配后故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p74:e1.  
- **has_symptom**: 案例2（起动后逐渐熄火故障）：2008年款广州本田雅阁2.0L、R20A3发动机、行驶4.8万km，出现阵发性的起动后逐渐熄火，且再次起动困难或无法起动。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p74:e2.  
- **has_diagnosis_step**: 案例2第1步：故障出现时先查点火系统，结果都正常；随后在燃油管路接上燃油压力表，并在油泵接头处并联21W试灯，对供油情况和油泵工作做同步检查。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p74:e2.  
- **has_finding**: 案例2第2步实测：钥匙转到ON位置，油压上升到270kPa且试灯点亮；起动发动机后试灯熄灭，发动机工作正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p74:e2.  
- **has_finding**: 案例2第3步：熄火后再次把钥匙拧到ON位置时故障出现，试灯不亮且油压表无变化。书中分析：系统静压力通常比工作压力低，所以熄火后再拧到ON位置油压应当上升，因此怀疑故障在PGM-FI主继电器。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p74:e2.  
- **has_diagnosis_step**: 案例2第4步：在蓄电池正极和ECM/PCM的A15号脚之间接入发光二极管，反复多次开启钥匙使故障出现后，发光二极管点亮，但试灯和油压表都没有变化，由此确定是PGM-FI主继电器故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p74:e2.  
- **has_finding**: 案例2的故障点确定为PGM-FI主继电器（正文中部分位置排印作PGM-F1）。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p74:e2.  
- **has_outcome**: 案例2处理结果：更换PGM-FI主继电器之后故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p74:e2.  
- **has_note**: 维修小结（案例2）：发动机油泵由PGM-FI主继电器1和主继电器2一起控制。钥匙拧到ON位置时主继电器1吸合，给电脑、喷油器和主继电器2送电；电脑收到主继电器1的输出信号后，向其A15号脚送2秒搭铁信号，让油泵继电器吸合2秒，为燃油系统蓄压。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p74:e3.  
- **has_note**: 维修小结（案例2）：把发光二极管接在A15号脚和蓄电池正极之间，是用来检查PGM-FI主继电器及电脑工作是否正常、油泵继电器有没有得到触发信号。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p74:e3.  
- **has_note**: 维修小结（案例2）：当油泵继电器发生故障，燃油系统里的剩余压力还能支撑发动机起动，但随着油压下降发动机就逐渐熄灭；由于油泵继电器工作不稳定，再次起动时供油不足甚至不供油，于是出现再起动困难或无法起动。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p74:e3.  
- **has_symptom**: 案例3（怠速不稳且经常熄火故障）：2008年款广州本田雅阁2.0L，怠速不稳且经常熄火，其他工况没有异常，ECM/PCM里也没有储存故障码。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p74:e4.  
- **has_diagnosis_step**: 案例3第1步：先拔下节气门体位置传感器的6芯插头做检查，发现端子触点接触良好。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p74:e4.  
- **has_diagnosis_step**: 案例3第2步：把节气门体拆下来检查开闭动作情况，结果伸缩平顺，没有卡滞。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p74:e4.  
- **has_finding**: 案例3第3步：检查火花塞，间隙1.1mm，符合技术要求；之后用发动机免拆清洗机清洗燃油系统，故障依旧没有排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p74:e4.  
- **has_finding**: 案例3第4步实测：用油压表测量燃油压力为410kPa，标准值是380～430kPa，属于正常范围。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p74:e4.  
- **has_finding**: 案例3第5步：检查4个喷油器，它们在所有工况下的喷油情况都正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p74:e4.  
- **has_diagnosis_step**: 案例3第6步：先断开电磁阀通往废气再循环阀的真空管，故障现象马上消失；再用手封住电控真空开关电磁阀那一侧的真空管，怠速下管内依然能感到真空，因此判定电控真空开关电磁阀有故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p74:e4, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p75:e1.  
- **has_finding**: 案例3的故障点判定为电控真空开关电磁阀（关闭不严、怠速时仍让真空通过）。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p75:e1.  
- **has_outcome**: 案例3处理结果：更换电控真空开关电磁阀之后故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p75:e1.  
- **has_note**: 维修小结（案例3）：电控废气再循环系统包含废气再循环阀、废气真空度调节阀与电控真空开关电磁阀三个部分，其中电控真空开关电磁阀控制着调节阀与废气再循环阀之间真空通道的通断；怠速、满负荷等工况下该电磁阀关闭，切断两者之间的真空通道，使废气再循环阀随之关闭、停止废气再循环。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p75:e2.  
- **has_note**: 维修小结（案例3）：这辆车的电控真空开关电磁阀关闭不严，废气再循环因此一直停不掉。满负荷等工况下新鲜混合气数量多，受废气影响相对小，发动机功率下降少、不易被察觉；而怠速时新鲜混合气少，就造成怠速不稳并经常熄火。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p75:e2.  
- **has_note**: 维修小结（案例3）：这辆车的废气再循环阀上装有位置传感器，用来检测废气再循环阀的工作异常，使故障灯点亮并储存故障码。按理本故障应在电脑内留下故障码，但因为电控真空开关电磁阀的漏气量比较小，位置传感器没有检测出来，所以电脑里没有储存故障码。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p75:e2.  
- **has_symptom**: 案例4（怠速有时抖动故障）：2008年款广州本田雅阁2.0L、R20A3发动机，此前因冷却液温度高拉缸在外地小修理厂大修，大修后一周左右出现怠速有时抖动严重、无规律熄火、加速不畅。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p75:e3.  
- **has_diagnosis_step**: 案例4第1步：先读取故障码，结果没有任何故障码输出。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p75:e3.  
- **has_finding**: 案例4第2步：拔下其中一缸的点火线圈，装上火花塞做跳火试验，起动发动机时火花很强，据此判断点火系统正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p75:e3.  
- **has_diagnosis_step**: 案例4第3步：打开节气门体看到积炭较多，于是清洗节气门体后试车，但没有好转。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p75:e3.  
- **has_finding**: 案例4第4步实测：接燃油压力表测得系统油压330kPa，低于标准值380～430kPa；检查燃油泵滤网发现过脏，更换滤网并清洗喷油器后压力升到360kPa，再起动试车故障仍然存在。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p75:e3.  
- **has_diagnosis_step**: 案例4第5步：用换件法拿同车型的节气门体做试验，故障现象和原来相同，说明问题不在节气门体。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p75:e3.  
- **has_diagnosis_step**: 案例4第6步：最后用相同车型的电脑换件后着车，故障没有变化，给维修增加了难度。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p75:e3.  
- **has_finding**: 案例4的故障点：发动机导线线束G101上靠近排气歧管处的一处搭铁螺栓未旋紧；拧紧后着车，怠速平稳、加速顺畅。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p75:e4.  
- **has_outcome**: 案例4处理结果：拧紧搭铁螺栓后进行路试，两个多小时一切正常，故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p75:e4.  
- **has_symptom**: 案例5（A/F传感器故障导致怠速游车）：2007年款广州本田雅阁、K24A4发动机，驾驶人反映怠速低、有游车，MIL曾点亮；起动后观察怠速忽高忽低并小幅游车，转速在730～810r/min范围内波动。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p75:e5.  
- **has_note**: 案例5第1步根据故障情况分析，可能的原因包括：IACV控制阀故障、燃油泵供油不足且油压不稳、喷油器故障、进气系统漏气、PCM控制系统故障等五项（书中以“可能”列出，非确诊）。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p75:e5, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p76:e1.  
- **has_diagnosis_step**: 案例5第2步：结合试车与驾驶人反馈，特约店凭维修经验先清洗了节气门体，但起动后怠速仍然是小幅游车。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p76:e1.  
- **has_finding**: 案例5第3步：因驾驶人反映故障灯曾点亮，用HDS读取DTC，发现故障码P0134（A/F传感器加热系统故障）。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p76:e2.  
- **has_finding**: 案例5第3步同时读取到故障码P1157（A/F传感器AFS+/AFS-线路电压过高）。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p76:e2.  
- **has_diagnosis_step**: 案例5第4步：用HDS清除故障码，之后故障码没有再出现；提取数据表从波形图看到，怠速时空燃比传感器电流最大到2.99mA、最小到-3.87mA并交替变化，而正常应在0mA附近、变化很小。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p76:e2.  
- **has_finding**: 案例5数据流另两项异常：空燃比下限值0.69、上限值2.0，正常值在1左右；ST燃油调整在0.82～1.47之间快速变化。书中认为这些数据说明PCM正根据空燃比传感器的信号不断调整喷油脉宽，从而造成怠速小幅游车，据此决定更换空燃比传感器。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p76:e2.  
- **has_finding**: 案例5：拆下A/F传感器检查时发现该传感器是副厂件。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p76:e2.  
- **has_finding**: 案例5的故障点判定为A/F（空燃比）传感器，且为性能存在偏差的副厂件。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p76:e2.  
- **has_outcome**: 案例5处理结果：更换A/F传感器后怠速恢复正常；复查数据表，A/F传感器数值在0mA左右，空燃比恢复到1左右，ST燃油调整回到1.01的正常状态，故障彻底排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p76:e2.  
- **has_note**: 维修小结（案例5）：A/F传感器在燃油控制系统中非常关键。传感器彻底坏掉时PCM能判断出它的故障；但如果只是性能上出现偏差，比如不能准确检测废气中氧的含量，PCM就会根据错误的信息发出错误的指令，从而引发更多问题。因此平时要多积累、多学习，了解HDS中各项参数。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p76:e3.  
- **has_symptom**: 案例6（EGR阀故障导致发动机熄火）：2011年款广州本田雅阁2.0L、行驶6.9万km，起步没力，有时会熄火。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p76:e4.  
- **has_finding**: 案例6第1步：按维修经验先检查燃油系统和三元催化转化器，发现三元催化转化器严重堵塞；清洗后故障有所减轻，但仍然会熄火。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p76:e4.  
- **has_finding**: 案例6第2步：再次试车并用HDS分析行驶数据，发现起步稍加速并保持该位置时发动机转速忽高忽低（见图3-14）；EGR升程控制指令很平稳，但EGR执行情况不稳定、上下波动，书中据此说明EGR阀存在卡滞故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p76:e4.  
- **has_finding**: 案例6的故障点判定为EGR阀卡滞（升程指令平稳而实际执行上下波动）。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p76:e4.  
- **has_outcome**: 案例6处理结果：更换EGR阀后再次用HDS分析行驶数据（见图3-15），数据恢复正常，故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p76:e4.  
- **has_symptom**: 案例7（空燃比传感器故障导致怠速时发动机抖动）：2013年款广州本田雅阁2.0L、行驶2.1万km，行驶中加速无力，怠速时发动机抖动强烈，且发动机故障灯点亮。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p76:e5.  
- **has_finding**: 案例7第1步：连接HDS读取到故障码P2A00（空燃比A/F传感器S1电路范围/性能问题），清除故障码后试车故障依旧，于是从此入手排查。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p76:e5.  
- **has_diagnosis_step**: 案例7第2步：对车辆试车并记录故障发生时的快摄数据（见图3-16）。从数据图可明显看出空燃比传感器信号在0mA附近不断做锯齿状波动，相对正常信号过于频繁；且HO2S信号处于0V左右，显示混合气偏稀。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p77:e3.  
- **has_finding**: 案例7：书中初步推断——可能是空燃比传感器故障、受到电磁干扰或者A/F传感器线束故障使其信号异常，ECM/PCM因此对混合气浓稀的调整出现异常，最终导致车辆动力不足和怠速抖动（原文为推断性表述，非最终确诊）。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p77:e3, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p78:e1.  
- **has_diagnosis_step**: 案例7第3步：对车辆的空燃比传感器和线束进行外观检查，线束没有破损，连接插头也没有锈蚀等痕迹，整体外观良好，于是更换了新的空燃比传感器。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p78:e1.  
- **has_finding**: 案例7的故障点最终落在空燃比（A/F）传感器上：更换新传感器后故障现象消失、P2A00通过检测。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p78:e1.  
- **has_outcome**: 案例7处理结果：更换传感器后按规定条件做行驶测试，故障现象消失；用HDS观察OBD状态（见图3-17），P2A00已通过ECM/PCM的检测，整车恢复正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p78:e1.  
- **has_symptom**: 第五节案例1（MAF/IAT传感器故障导致加速迟钝）：2008年款广州本田雅阁2.0L，行驶4万km后出现发动机加速不良、反应迟钝的现象。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p79:e1.  
- **has_note**: 第五节案例1：书中随故障现象列出可能的故障原因——火花塞故障、燃油泵故障、油品质量差、ECM/PCM故障、传感器故障等（为候选原因，不是确诊结论）。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p79:e1.  
- **has_diagnosis_step**: 第五节案例1第1步：用HDS读取发动机故障码，结果无任何显示。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p79:e1.  
- **has_finding**: 第五节案例1第2步：拆下火花塞检查，发现其颜色不正常且积炭严重，书中据此说明油品质量不过关。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p79:e1.  
- **has_symptom**: 案例1（承接上一章第五节）的故障现象为发动机加速迟钝，本页范围给出其后续诊断步骤。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p80:e1.  
- **has_diagnosis_step**: 案例1步骤3：换上新火花塞，把油箱内原有汽油彻底抽净后改加97号汽油，再次路试时故障仍然存在、没有好转。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p80:e1.  
- **has_diagnosis_step**: 案例1步骤4：检查燃油压力，结果显示正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p80:e1.  
- **has_diagnosis_step**: 案例1步骤5：用HDS读取数据流时发现MAF传感器电路电压过低，于是决定对MAF传感器及其相关线路进行检查。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p80:e1.  
- **has_diagnosis_step**: 案例1步骤6至8：断开MAF/IAT传感器5针插接器插头，将点火开关转至ON位置，按图3-19测量该插接器5号端子与车身搭铁之间的电压，实测为蓄电池电压（12.5V），属于正常状态。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p80:e1.  
- **has_diagnosis_step**: 案例1步骤9至10：将点火开关置于LOCK（0）挡，随后测量MAF/IAT传感器5针插接器上3号端子对车身搭铁的电阻，读数约200kΩ，落在正常技术范围内。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p80:e1.  
- **has_diagnosis_step**: 案例1步骤11：将MAF/IAT传感器替换后，用HDS重新设定ECM/PCM并执行其怠速学习程序，再次读取故障码时没有显示。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p80:e1.  
- **has_outcome**: 案例1步骤12：更换MAF/IAT传感器后，故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p80:e1.  
- **has_note**: 案例1维修小结：平时借助HDS留存车况良好车辆的数据流，掌握正常车辆主要参数的参考水平，对提高维修效率很有帮助。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p80:e1.  
- **has_finding**: 书中通过替换验证判定案例1的故障原因是MAF/IAT传感器本身损坏（线路测量均正常，更换传感器后故障排除）。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p80:e1.  
- **has_symptom**: 案例2故障现象：一辆2007年款广州本田雅阁2.4L轿车（配K24A4发动机）行驶2.5万km后出现发动机加速缓慢、动力不足。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p80:e2.  
- **has_diagnosis_step**: 案例2步骤1至2：先用检测仪检测PGM-FI系统和A/T系统，没有故障码；D位与R位的失速转速都是2500r/min，属正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p80:e2.  
- **has_diagnosis_step**: 案例2步骤3至4：时滞试验结果为D位1.1s、R位1.2s，各档位反应都正常；对发动机及自动变速器的基础检查也未发现异常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p80:e2.  
- **has_diagnosis_step**: 案例2步骤5：用检测仪读取PGM-FI系统的动态数据流，进气压力传感器、节气门位置传感器等信号正常，点火正时、喷油时间以及VTEC电磁阀等动力相关数据也都没有异常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p80:e2.  
- **has_finding**: 案例2步骤6：路试发现故障在发动机转速2300～2600r/min时表现最明显，只能靠加大节气门开度来提速；由于该转速区间正是VTEC系统开始工作的时候，书中断定动力下降与VTEC系统有关。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p80:e2, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p81:e1.  
- **has_diagnosis_step**: 案例2中为人为失效VTEC系统，将原VTEC电磁阀的导线插头断开并与新电磁阀相连，另给新电磁阀接一条地线并用电工胶布临时固定以防短路；原车电磁阀不动，仅把导线改接到新电磁阀上。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p81:e1.  
- **has_finding**: 案例2步骤7：试车对比表明，VTEC系统被人为失效之前与之后，车辆行驶表现差别很小，仍然感到加速缓慢、动力不足，因此书中肯定VTEC系统存在故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p81:e1.  
- **has_diagnosis_step**: 案例2步骤8：测量系统油压，在转速3000r/min时接通电磁阀，测得VTEC工作油压为2.0kgf/cm²，不正常（标准油压应大于2.5kgf/cm²）；而发动机机油压力为3.5kgf/cm²，属正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p81:e1.  
- **has_finding**: 案例2步骤9：将电磁阀总成拆下检查，看到VTEC电磁阀的滤清器已严重堵塞；测得电磁阀电阻为14.8Ω，通电试验其工作正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p81:e1.  
- **has_outcome**: 案例2步骤10：清洗电磁阀的滤清器并将电磁阀重新装好，起动发动机重测VTEC系统油压为2.6kgf/cm²，系统工作正常，故障彻底排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p81:e1.  
- **has_note**: 案例2维修小结：加速缓慢、动力不足在电控发动机中属于常见且综合性的故障；排除带VTEC系统的机型时，除其他相关系统外还必须考虑VTEC系统对加速性能的影响，尤其在专用检测仪读不出故障码时，VTEC系统的故障往往被忽略，会增加维修难度。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p81:e1.  
- **has_symptom**: 案例3故障现象：一辆2008年款广州本田雅阁2.0L轿车（配R20A3发动机），行驶时踩下加速踏板感觉加速迟缓，同时发动机故障灯点亮。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p81:e2.  
- **has_finding**: 案例3步骤1：用HDS检测发动机电控系统，显示故障码P0335（曲轴位置CKP传感器无信号），但检查发现该传感器本身没有问题。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p81:e2.  
- **has_diagnosis_step**: 案例3步骤2：断开曲轴位置（CKP）传感器3芯插头并打开点火开关，测得1号端子与车身搭铁之间电压12V、1号与2号端子之间电压12V、3号端子与车身搭铁之间电压5V，这表明传感器到发动机ECM/PCM的连接线束没有异常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p81:e2.  
- **has_diagnosis_step**: 案例3步骤3：重新检查线路、线束和传感器之后决定更换ECM/PCM，但更换后试车发现故障仍然没有排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p81:e2.  
- **has_finding**: 案例3步骤4：用示波器查看电脑CKP信号，怠速时正常，而当转速升至1500～2000r/min区间时波形变得混乱；书中由此判断故障原因可能是外部信号干扰，并因问题出现在2000r/min左右而怀疑是发电机干扰。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p81:e2.  
- **has_outcome**: 案例3步骤5：更换发电机总成后，故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p81:e2.  
- **has_note**: 案例3维修小结：由于发电机损坏，其输出的电压信号不稳定，该信号对CKP传感器形成干扰，从而引起电脑的判断错误。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p81:e2.  
- **has_symptom**: 案例4故障现象：一辆2007年款广州本田雅阁轿车（配K20A7发动机）行驶8.1万km，加速反应迟钝且中速加速时特别明显；匀速行驶未见异常；熄火5min后重新起动比较困难。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p81:e3.  
- **has_diagnosis_step**: 案例4步骤1至2：用HDS连接车辆查看PGM-FI系统，无故障码；随后设定行车记录仪记录车辆数据。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p82:e1.  
- **has_finding**: 案例4步骤3：读取数据发现空燃比传感器显示混合气过稀，后氧传感器也显示混合气过稀，且ST数值长时间达到1.47；书中认定混合气过稀是导致该车加速无力的最终原因。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p82:e1.  
- **has_diagnosis_step**: 案例4步骤4：车主还反映车辆冷车起动比较困难，书中据此初步判定故障为燃油系统压力过低所致。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p82:e1.  
- **has_finding**: 案例4步骤5：测量发现燃油系统压力不足，检查燃油管路并无泄漏，怀疑可能是燃油泵故障；拆下燃油泵后发现其压力调节阀装配不到位、卡口松脱，从而导致泄压。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p82:e1.  
- **has_outcome**: 案例4步骤6：更换压力调节阀、重新组装燃油泵之后，故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p82:e1.  
- **has_note**: 案例4维修小结：合理利用HDS的相关数据，可以缩小故障排查范围、提高故障判定的准确度，从而达到最快的工作效率。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p82:e1.  
- **has_symptom**: 案例5故障现象：一辆2007年款广州本田雅阁2.4L轿车行驶10万km，车主反映该车高速行驶时动力不足（开启空调后尤为突出），最高车速被限制在135km/h。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p82:e2.  
- **has_diagnosis_step**: 案例5步骤1：对车辆试车并用HDS记录发动机、自动变速器数据，加速踏板踩到底后车速确实如车主所说最高只能达到135km/h。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p82:e2.  
- **has_diagnosis_step**: 案例5步骤2至3：检查空气滤清器和火花塞状态均未发现异常；检测气缸压力，各缸都在11kgf/cm²以上，高于9.5kgf/cm²的极限值，缸压正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p82:e2.  
- **has_diagnosis_step**: 案例5步骤4至5：分析行驶时发动机数据，进气、燃油供给、排气、VTEC等系统未见异常，变速器各换档点也正常；失速测试得到各档位失速转速约2000r/min，大体符合维修参数要求。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p82:e2.  
- **has_finding**: 案例5步骤6：失速测试数据中发现，加速踏板踩到底时TP传感器和APP传感器A的数值都偏小，APP传感器A最高只有2.98V（标准为4.5V），书中怀疑加速踏板行程受限、不能完全踩到底。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p82:e2.  
- **has_finding**: 案例5步骤7：检查加速踏板时发现该车地板做过改造，地板垫很厚，导致加速踏板踩下去时无法完全踩到底。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p82:e2.  
- **has_outcome**: 案例5步骤8至9：将地板垫处理后重新检查，APP传感器A数值恢复到4.5V左右（见图3-20），APP传感器信号恢复正常；路试中车速最高达到180km/h且加速良好，故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p82:e2.  
- **has_note**: 案例5维修小结：从2006年款开始雅阁车辆采用了电子节气门控制，对这类电子控制系统进行维修时，必须使用诊断工具进行分析。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p82:e2.  
- **has_symptom**: 案例6故障现象：一辆2013年款广州本田雅阁2.4L轿车行驶2.9万km，行驶中最高车速较正常车偏低，且燃油消耗量大。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p83:e1.  
- **has_diagnosis_step**: 案例6步骤1：先更换了火花塞和空气流量计传感器，并按技术要求清洗电子节气门，试车后故障依旧。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p83:e1.  
- **has_finding**: 案例6步骤2：用HDS分析发动机行驶数据（见图3-21），可见CLV与MAP传感器之间存在异常——TP与MAP基本平稳时CLV却出现明显波动，实际进气量同MAP读数差距过大，显示进气量不足。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p83:e1.  
- **has_note**: 书中解释：CLV（计算的负荷值）是当前空气流量与气流峰值之比，指示发动机功率利用率的百分数，代表此时的实际进气量；MAP传感器与CLV两个参数之间有一定对应性，即有多大的进气压力就应有对应的进气量，若进气压力较大却没有相应进气量，一般是排气不畅引起的。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p83:e1.  
- **has_outcome**: 案例6步骤4：对排气系统检查时发现三元催化转化器存在严重堵塞（见图3-22），更换三元催化转化器后故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p83:e1.  
- **has_note**: 案例6维修小结：用HDS正确分析发动机数据有助于最终找到故障点；如果把重点放在控制电路上就会走弯路，使维修复杂化、浪费时间而无法确定故障点。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p83:e1.  
- **has_symptom**: 案例7故障现象：一辆2014年款广州本田雅阁2.4L轿车行驶6000km，行驶时发动机故障灯点亮，并且起步加速困难。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p83:e2.  
- **has_finding**: 案例7步骤1：用HDS发现多个系统存在DTC且可以清除，但故障再现时依然出现P0123（TP传感器(A)电压过高）的故障码。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p83:e2, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p84:e1.  
- **has_finding**: 案例7步骤2：从快摄数据（见图3-23）可以看到，车辆起动时TP传感器开度急剧上升直至全开，说明TP信号是异常的。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p84:e1.  
- **has_diagnosis_step**: 案例7步骤3：由于TP传感器与节气门做成一体，于是更换了整个节气门体（见图3-24）。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p84:e1.  
- **has_outcome**: 案例7步骤4：更换节气门体后试车并读取数据流（见图3-25），一切正常，故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p84:e1.  
- **has_note**: 书中指出：燃油系统故障一般表现为可燃混合气过稀或过浓，主要现象是发动机加速无力或冒黑烟，并给出了常用的诊断步骤。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p85:e1.  
- **has_diagnosis_step**: 书中规定发动机混合气过稀的故障按图3-26所示的诊断流程进行排查（流程图内容因reader无图像输入未抽取）。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p85:e1.  
- **has_diagnosis_step**: 书中规定发动机混合气过浓的故障按图3-27所示的诊断流程进行排查（流程图内容因reader无图像输入未抽取）。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p85:e1.  
- **has_symptom**: 案例8（燃油喷射系统故障实例1）故障现象：一辆2008年款广州本田雅阁2.0L轿车行驶3.8万km，冷车时行驶表现一切正常；热车之后发动机转速最高只能到4500r/min，且无论变速器处于哪个档位，最高车速都只有130km/h，但发动机故障灯并未点亮。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p85:e2.  
- **has_diagnosis_step**: 案例8接续部分：先用HDS检测仪读取发动机故障码，结果未发现异常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p86:e1.  
- **has_finding**: 最终确定故障点为发动机油底壳因凹陷变形，使机油压力下降。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p86:e1.  
- **has_finding**: 油底壳凹陷导致机油压力下降，进而使VTEC系统工作异常，书中据此判定故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p86:e1.  
- **has_note**: 书中说明：VTEC系统在发动机较大负荷时才进入工作状态，用于提高发动机动力性；若该系统出现异常，必然严重影响车辆的高速行驶状态。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p86:e1.  
- **has_outcome**: 处理结果：更换油底壳和机油滤清器后，发动机转速明显提高。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p86:e1.  
- **has_symptom**: 同一车辆后续又出现加速不畅：急加速时发动机转速达到4000r/min便不能再上升，变速器也只能升至3档；若缓加速则跳档一切正常，但车速仅能达到120～130km/h，变速器并未出现打滑。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p86:e1.  
- **has_finding**: 针对二次故障检查后发现燃油滤清器过脏。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p86:e1.  
- **has_finding**: 针对二次故障检查后发现空气滤清器过脏。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p86:e1.  
- **has_outcome**: 处理结果：把燃油滤清器和空气滤清器都换掉以后，发动机工作恢复正常，故障彻底排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p86:e1.  
- **has_note**: 维修小结（书中观点）：这是发动机机油系统与混合气过稀叠加的综合性故障，既造成发动机工作异常，还会影响其他相关部件的使用寿命。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p86:e1.  
- **has_symptom**: 故障现象：一辆2008年款广州本田雅阁2.0L轿车，行驶里程不到1.3万km，踩加速踏板感觉比以前重。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p86:e2.  
- **has_finding**: 对发动机做基本检查时发现节气门体处出现严重积炭。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p86:e2.  
- **has_note**: 书中分析：车辆使用过程中，随空气流入的细小尘埃与进气歧管处的细微油分相遇并黏附，在长期高温条件下逐渐结成积炭，从而造成节气门动作迟缓。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p86:e2.  
- **has_outcome**: 处理结果：拆下空气滤清器进气软管，用清洗剂把节气门体周围清洗干净后试车，车辆恢复正常，故障彻底排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p87:e1.  
- **has_symptom**: 故障现象：一辆2007年款广州本田雅阁2.4L轿车，已行驶8万km，停放一年后再使用时发动机工作状态极差，有异响且加速不畅，工作不到20分钟冷却液温度即达110℃，散热器“开锅”。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p87:e2.  
- **has_diagnosis_step**: 检查步骤：冷却系、散热器和水管检查均正常；冷却液较脏，更换新冷却液后冷车起动，冷却液循环良好，发动机工作15分钟内温度正常，高低速电子扇都能正常工作。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p87:e2.  
- **has_finding**: 实测结果：发动机继续运转后冷却液温度持续上升，约25分钟时散热器再次“开锅”。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p87:e2.  
- **has_diagnosis_step**: 检查步骤：拆下水泵检查未发现任何异常；随后拆掉节温器使冷却系始终保持大循环，起动发动机试车，故障依旧。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p87:e2.  
- **has_finding**: 检查发现：发动机机油没有渗水迹象，但质地偏稀、颜色偏黑。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p87:e2.  
- **has_finding**: 解体检查发现：曲轴拉伤严重且超过修复极限，曲轴轴承、连杆轴承也严重拉毛；车主换了一台新发动机后，冷却液温度仍然过高。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p87:e2.  
- **has_finding**: 怀疑消声器有故障：用手使劲振动消声器听到响声；因车停放一年，其内部严重腐蚀、锈烂成碎粒，堵住排气管出口，造成发动机排气不畅、温度不断升高。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p87:e2, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p88:e1.  
- **has_note**: 书中分析故障链：排气受阻导致发动机温度持续升高，使机油变质并形成烟尘微粒，机油因此不仅失去润滑作用反而加剧磨损，最终令发动机严重受损。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p88:e1.  
- **has_outcome**: 处理结果：更换排气管消声器后，故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p88:e1.  
- **has_symptom**: 故障现象：一辆2008年款广州本田雅阁2.0L轿车，行驶里程9.7万km，行驶过程中发动机冷却液温度过高，冷却液从散热器溢出，最终车辆无法行驶。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p88:e2.  
- **has_finding**: 初步检查发现节温器打不开，导致发动机冷却液温度过高。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p88:e2.  
- **has_finding**: 更换节温器后试车，冷却液温度依旧高于正常值，同时新增两个故障：一是发动机故障警告灯点亮，二是点火开关关闭后散热器电子扇仍然常转。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p88:e2.  
- **has_finding**: 连接专用故障诊断仪检测，设备显示故障码P0335：曲轴位置（CKP）传感器无信号。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p88:e2.  
- **has_diagnosis_step**: 用HDS清除故障码后起动发动机试车，故障警告灯依然点亮，故障码再次出现。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p88:e2.  
- **has_finding**: 测量发动机飞轮侧的CKP位置传感器，电阻趋于∞，说明传感器出现故障；拆下后可见磨损痕迹。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p88:e2.  
- **has_outcome**: 阶段结果：更换CKP位置传感器后重新试车，故障警告灯不再点亮，但冷却液温度仍然偏高。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p88:e2.  
- **has_finding**: 检查冷却液温度传感器ECT2，发现其指示温度与标准值不同；更换后散热器电子扇常转故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p88:e2.  
- **has_finding**: 检查各缸火花塞发现：位于正时齿带轮一侧的第1缸火花塞颜色发白，书中据此表明气缸内进水。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p88:e2.  
- **has_finding**: 检查散热器内冷却液，发现其中始终存在气泡，书中判定为气缸垫密封不良导致冷却液泄漏，从而引起冷却系统温度过高。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p88:e2.  
- **has_outcome**: 处理结果：更换发动机气缸垫后，发动机温度恢复正常，故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p88:e2.  
- **has_symptom**: 故障现象：一辆2008年款广州本田雅阁2.4L轿车，行驶中发动机温度经常很高，不到1小时就“开锅”。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p88:e3.  
- **has_diagnosis_step**: 检查步骤：打开散热器盖，冷却液面只是略微偏低；补足防冻液后试车，行驶约30分钟发动机仍“开锅”。经询问，车主确认该车加注的是本田专用防冻液，未混加其他成分。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p88:e3.  
- **has_diagnosis_step**: 检查步骤：拆下发动机节温器和水泵检查，两者均正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p88:e3.  
- **has_finding**: 实测数据：发动机怠速状态下点火正时约8°，处于标准值6°～10°的规定范围内。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p88:e3.  
- **has_finding**: 检查发现：发动机冷却液温度已经很高时，电子冷却风扇不能转动。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p88:e3.  
- **has_finding**: 检查点火主继电器、控制器、ECT2、电动机等相关元器件后，发现风扇电动机控制电路的线束被改动过，且风扇电动机控制继电器为常闭式触点。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p88:e3.  
- **has_outcome**: 处理结果：更换与原车匹配的控制继电器后，故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p89:e1.  
- **has_symptom**: 故障现象：一辆2008年款广州本田雅阁2.4L轿车，低速或高速行驶时散热器温度很高，但在城市路面中速行驶时不出现；试车结果与车主反映一致，冷却液温度变化起落很大。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p89:e1.  
- **has_diagnosis_step**: 检查步骤：用手触摸上、下水管，感觉两端冷却液温差很大，据此确定冷却液循环不畅。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p89:e1.  
- **has_finding**: 卸下节温器用开水浇其阀门：正常时节温器遇开水阀门应迅速打开，但此车节温器无反应，书中判断这是该车冷却液温度偏高的原因。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p89:e1.  
- **has_outcome**: 处理结果：更换节温器后重新试车，故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p89:e1.  
- **has_note**: 维修小结（书中观点）：此类水温偏高现象的诱因很多——散热片中积攒杂物会引起散热不畅；电子扇不能正常工作时也会造成同样后果；其中节温器失效的可能性最大，因为不少车的节温器容易出故障；此外防冻液质量不佳也会使冷却液温度升高，应加以注意。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p89:e1.  
- **has_symptom**: 故障现象：一辆2008年款广州本田雅阁2.4L轿车，行驶里程23890km，急加速或踩制动踏板时发动机抖动严重。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p89:e2.  
- **has_diagnosis_step**: 先用本田专用检测仪HDS检测发动机控制单元，无故障码；读取数据流也无异常，发动机怠速运转平稳。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p89:e2.  
- **has_diagnosis_step**: 排查过程：清洗节气门体后试车故障依旧；检查火花塞未见异常；用油压表测得燃油系统供油压力约350kPa，与标准相符；更换节气门体后故障依然存在。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p89:e2.  
- **has_finding**: 检查线路时发现位于节气门旁边进气道上的一根搭铁线虚接；据维修资料，此处为点火控制模块的搭铁线。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p89:e2.  
- **has_outcome**: 处理结果：把虚接的搭铁线重新处理并紧固后试车，故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p89:e2.  
- **has_note**: 维修小结（书中观点）：由于点火控制模块搭铁线连接不良，车辆急加速及制动时发动机前后晃动较大，使搭铁线接触不良而断火，从而引起发动机抖动。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p89:e2.  
- **has_symptom**: 故障现象：一辆2008年款广州本田雅阁2.4L轿车，发动机暖机过程中一切正常，回到怠速时转速也正常稳定，但只要加速超过3000r/min，发动机就出现“喘气”现象。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p89:e3.  
- **has_diagnosis_step**: 排查过程：进气系统和各部管路的连接都正常，也没有真空泄漏。随后把快怠速阀、怠速控制电动机、发动机 ECM/PCM、冷却液温度传感器、节气门位置传感器和歧管绝对压力传感器等电器件逐一检测或互换，结果都没发现异常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p89:e3, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p90:e1.  
- **has_diagnosis_step**: 排查过程：测量气缸压力和燃油压力均正常；清洗喷油器、更换火花塞后故障未见好转，故障排除一度陷入停滞。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p90:e1.  
- **has_finding**: 逐一检查进气系统时发现：通往EGR电磁阀和EGR真空阀的真空管路上的标号与维修手册给出的标准不符，即真空管错接。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p90:e1.  
- **has_outcome**: 处理结果：把真空管按正确方式连接后，故障消失。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p90:e1.  
- **has_note**: 维修小结（书中机理分析）：真空管错接后，EGR阀在不该工作时获得真空而开启，一部分废气进入进气歧管；歧管绝对压力传感器检测到真空度下降，通知发动机控制单元增加燃油喷射量使转速上升；但此时节气门信号为关闭、进入进气管的又是部分废气，控制单元便再次调整供油量，如此反复形成“喘气”。冷车时发动机转速较高，即便有额外废气进入表现也不明显。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p90:e1.  
  Counterexamples: 冷；车；时；因；转；速；高；，；故；障；表；现；不；明；显
- **has_symptom**: 故障现象：一辆2008年款广州本田雅阁2.4L发动机，怠速运转时气缸内出现“哒哒”的异常响声，行车时故障消失。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p90:e2.  
- **has_diagnosis_step**: 检查步骤：用听诊器检测后判断故障部位在发动机下部；因异常在冷态时出现，书中认为故障可能是机油润滑不良所致。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p90:e2.  
- **has_diagnosis_step**: 检查步骤：检查发动机机油未见异常，且该车刚在4S店保养不久；在冷却液温度达到90℃的怠速状态下测得机油压力约75kPa，处于正常技术范围内。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p90:e2.  
- **has_finding**: 因声源在发动机下部，拆下油底壳检查机油喷嘴（见图3-29 发动机润滑系统），发现1缸喷油嘴有轻微变形，不能对1缸进行良好润滑，从而产生异响。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p90:e2.  
- **has_outcome**: 处理结果：更换1缸机油喷嘴并重新加注本田专用润滑油后起动发动机，异响排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p90:e2.  
- **has_note**: 维修小结（书中观点）：2008年款雅阁的发动机润滑系统中，活塞与连杆由机油喷嘴直接供给机油润滑；维修过程中充分了解各系统的工作情况十分重要，有利于快速锁定故障部位，节省时间、提高工作效率。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p91:e1.  
- **has_symptom**: 故障现象：一辆2007年款广州本田雅阁2.0L轿车，行驶到3万km时发动机故障灯点亮。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p91:e1.  
- **has_finding**: 用HDS读取故障码为P2238：A/F传感器线路电压低；利用HDS快摄数据发现A/F一直保持在-2.86mA无变化，该数值也印证了线路电压低。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p91:e1.  
- **has_finding**: 实测数据：HDS数据列表显示A/F传感器加热器处于关闭状态，后氧传感器正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p91:e1.  
- **has_diagnosis_step**: 检查步骤：断开ECM插头和A/F传感器插头，测量插头侧A31脚对搭铁是否短接，结果未出现短路。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p91:e1.  
- **has_diagnosis_step**: 排查过程：更换A/F传感器后，故障依旧。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p91:e1.  
- **has_finding**: 重新检测线路：断开A/F传感器插头、打开点火开关，测得AFS-（1号脚）对搭铁电压1.75V、AFS+（2号脚）对搭铁电压2.12V，两脚电势差0.47V，均正常；A/F传感器4号脚对搭铁电压12V，表现正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p91:e1.  
- **has_finding**: 实测数据：插好A/F传感器插头并起动车辆，测得插头4号脚电压14.5V，属正常范围；而3号脚电压为14.5V，不正常——正常值应在10V左右。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p91:e1.  
- **has_finding**: 由此判定发动机ECM的A10脚没有为A/F传感器加热器提供10V电压，加热器无电流通过，故数据列表显示“空燃比加热器关闭”。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p91:e1.  
- **has_outcome**: 处理结果：更换发动机ECM后，故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p91:e1.  
- **has_note**: 维修小结（书中观点）：A/F传感器电流保持-2.86mA的原因，可能与A/F传感器本身的灵敏度有关，也可能是发动机控制电脑内部故障——即使控制电脑能接收到AFS-与AFS+的数值，其内部异常时同样会出现这类现象。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p91:e1.  
- **has_symptom**: 故障现象：一辆2006年款广州本田雅阁2.4L轿车，车速达到110km/h时发动机室出现“嗡嗡”的异常响声且非常严重；路试还确认转动转向盘时响声更大。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p91:e2.  
- **has_diagnosis_step**: 排查过程：先检查发动机室内的紧固螺栓并按规定力矩重新拧紧，路试后故障依旧；随后将车辆升离地面并起动发动机，用听诊仪检测未感到异常响声。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p91:e2.  
- **has_finding**: 变速杆置D位，加速的同时左右转动转向盘，转向机检查正常；车速达85km/h时响声出现，用听诊仪听到声音来自助力泵；拆下助力泵分解后发现内转子有磨损，说明助力泵发生故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p91:e2.  
- **has_outcome**: 处理结果：更换助力泵并同时更换助力泵油，试车后故障症状消失，故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p91:e2.  
- **has_symptom**: 车主反映该车在换档的一瞬间自动变速器会发出异响，而换档完成之后车辆又恢复一切正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p92:e1.  
- **has_diagnosis_step**: 诊断时将自动变速器置于空档并对发动机做加速测试，转速升到4500r/min时发动机出现向后倾斜现象，同时听到吱吱响声，维修人员凭经验判断应是支脚损坏。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p92:e1.  
- **has_finding**: 常规检查发现发动机后支脚上出现油迹，再仔细检查确认该支脚已经破裂。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p92:e1.  
- **has_outcome**: 更换发动机后支脚之后进行路试，故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p92:e1.  
- **has_note**: 书中的推理要点：换档之后一切工作正常，据此说明自动变速器和发动机本身并未出现故障，从而把排查方向引向支脚。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p92:e1.  
- **has_note**: 注意事项：自动变速器发生故障与发动机及电控系统关系密切，必须先确认故障位于自动变速器内部的具体部件，之后才能对其进行拆卸检修。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p92:e2.  
- **has_note**: 注意事项：举升或支撑车辆时，如果只需要顶起汽车的前端或后端，必须用三角木把车轮塞住。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p92:e2.  
- **has_note**: 注意事项：拆检电气元件之前应先拆下蓄电池负极搭铁线；断电可能使音响系统、防盗系统等锁死，并导致某些系统的设定参数丢失，因此断电前必须做好相关记录。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p92:e2.  
- **has_note**: 注意事项：换新熔丝时，其电流额定值必须与原规定相当，不允许使用电流值超过或低于规定的熔丝；检测电气元件时要用量程合适的数字万用表，防止损坏零件。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p92:e2.  
- **has_note**: 注意事项：分解自动变速器之前要对其外部彻底清洗，防止脏物污染内部零件，因为即使是细小杂物也会引起液压系统故障；分解后的各零件要彻底清洗，各油道和油孔用压缩空气吹通确保不堵塞，建议用自动变速器油或煤油清洗零件，洗后用风干方式干燥。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p92:e2.  
- **has_note**: 注意事项：拆卸自动变速器时所有零件应按顺序放好以便装复，尤其是分解阀体总成时，阀门应与弹簧放在一起；装配前仔细检查各零件与总成，零件损坏应更换，总成损坏应分解检修。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p92:e2.  
- **has_note**: 注意事项：开口销、密封元件等一次性零件不可重复使用；衬套因磨损需更换时配套零件必须一整套更换；滚针轴承和座圈滚道磨损或损坏时应予更换。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p92:e2.  
- **has_note**: 注意事项：所有密封圈、旋转件和滑动表面在装配前都要涂抹自动变速器油；更换新的离合器、制动器摩擦片时，装配前必须将其放入自动变速器油中浸泡至少15min。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p92:e2.  
- **has_note**: 注意事项：可以利用润滑脂（黄油）把小零件粘在相应位置上以便组装，但是在有油道的地方禁止使用。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p92:e2.  
- **has_note**: 注意事项：所有滚针轴承与座圈滚道都应有正确的位置和安装方向；密封垫或类似零件上不能使用密封胶；各零件、总成按拆卸的相反顺序装配，螺钉应按规定力矩拧紧；所有拆装过程应尽量使用专用工具。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p92:e2, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p93:e1.  
- **has_note**: ATF液面检查流程：把车辆停在平坦地面上；拉起驻车制动器防止滑动；确认自动变速器油管和壳体中没有ATF泄漏；在P位起动发动机并升温至正常工作温度（以散热器风扇起动为标志）后关闭发动机，升温时间不得超过散热器风扇起动两次的时间；踩住制动踏板切换变速杆，在每个档位范围都暂停一下，最后挂回P位；取下自动变速器油尺用干净抹布擦净；把油尺插回导管并对齐，再取出读数。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p93:e1.  
- **has_note**: 液面判定：油尺读数应位于上限标记（A）与下限标记（B）之间（参见图3-30）；若液位低于下限标记则把ATF添加到合适位置，若高于上限标记则把多余的变速器油排放至规定位置。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p93:e1.  
- **may_indicate**: 表3-1：ATF出现红棕色但没有烧焦气味时也属于正常状态，引起褪色的主要原因是ATF油被氧化。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p93:e2.  
- **may_indicate**: 表3-1：ATF呈浅红或粉红色说明被水污染，必须彻底检查自动变速器并找出故障部位及零件。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p93:e2.  
- **may_indicate**: 表3-1：ATF呈红棕色、有烧焦气味并发现金属微粒时，说明自动变速器内动力传动元件发生故障（微粒会阻塞油管、换档控制阀并引发各种故障）；发现大量金属微粒时应找出故障零件并更换，必要时更换总成；由于颗粒可能阻塞油管或变速器油道，还应进行清洗操作，主要包括换档电磁阀以及液压元件。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p93:e2.  
- **may_indicate**: 表3-2：驱动档无移动或者打滑的可能原因包括ATF液位低、换档拉索破损或失调、换档拉索接头和变速器或箱体磨损、自动变速器油泵磨损或黏滞、调节器阀卡滞或弹簧磨损、自动变速器油滤网堵塞、主轴磨损或损坏、传动齿轮磨损或损坏、变速器与发动机组装错误、驱动桥脱离、飞轮跳动量过大等。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p94:e1.  
- **may_indicate**: 表3-2：倒档无移动或者打滑的可能原因包括ATF液位低、自动变速器油不足且有燃烧气味、自动变速器油变质、换档拉索或驻车空档位置调整不当、换档电磁阀E故障、换档拨叉轴卡滞、倒档蓄压器故障、倒档离合器故障、倒档齿轮磨损或损坏。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p94:e1.  
- **may_indicate**: 表3-2：加速时打滑的可能原因包括输入速度传感器故障、电磁阀电路故障、自动变速器油不足且有燃烧气味、水混入变速器内或使用不正确的自动变速器油、换档阀体损坏或卡滞、变速驱动桥内部零件故障等。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p94:e1.  
- **may_indicate**: 表3-2：加速不良且在R位失速转速低的可能原因包括发动机输出功率不足、液力变矩器离合器活塞故障、锁定换档阀故障。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p94:e1.  
- **may_indicate**: 表3-2：发动机怠速振动的可能原因包括发动机与变速器支架组装不良、ATF液位低、换档电磁阀E故障、驱动盘故障或变速器组装不当、发动机输出动力不足、液力变矩器离合器活塞故障、自动变速器油泵磨损或黏滞、锁定换档阀故障等。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p94:e1.  
- **may_indicate**: 表3-2：变速器不换档的可能原因包括输入轴速度传感器故障、输出轴速度传感器故障等、自动变速器油压过低、换档拉索破损或失调等。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p94:e1.  
- **may_indicate**: 表3-2：在所有升档和降档过程时振动过大或有爆燃现象的可能原因包括自动变速器离合器压力控制电磁阀故障、输入轴（主轴）速度传感器故障、输出轴（中间轴）速度传感器故障、自动变速器油温度传感器故障等、单向阀球卡滞、蓄压器故障、离合器故障。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p94:e1.  
- **may_indicate**: 表3-2：驾驶过程中产生振动的可能原因包括发动机故障、飞轮跳动量过大、发动机和自动变速驱动桥安装不正确、排气管谐振引起、驱动轴故障、轮胎失衡、传动系统和车身被碰击等。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p94:e1.  
- **may_indicate**: 表3-2：驾驶过程中有噪声的可能原因包括发动机故障、发动机和自动变速驱动桥安装不正确、排气管谐振引起、驱动轴故障、轮胎失衡、传动系统和车身被碰击、悬架系统故障等。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p94:e1.  
- **may_indicate**: 表3-2：变速杆在所有位置时变速器均有噪声的可能原因包括自动变速器油泵磨损或损坏、主轴轴承、中间轴轴承或辅助轴轴承故障。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p94:e1.  
- **may_indicate**: 表3-2：变速杆操作不顺畅的可能原因包括变速器档位开关故障或失调、换档拉索破损或失调、换档拉索与变速器或车身连接接头磨损等故障。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p94:e1.  
- **may_indicate**: 表3-2：变速器不能换档至P位的可能原因包括换档拉索破损或失调、换档拉索与变速器或车身连接接头磨损、驻车机构故障。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p94:e1.  
- **may_indicate**: 表3-2：不能提高发动机转速、发动机在低转速状态下变速器升高档的可能原因为VTEC摇臂故障。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p94:e1.  
- **may_indicate**: 表3-2：液力变矩器离合器不能啮合的可能原因包括变速器档位开关故障或失调、换档拉索破损或失调、换档拉索与变速器或车身之间的接头磨损。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p94:e1.  
- **has_symptom**: 该车因涉水导致发动机浸水、水进入气缸把连杆顶弯，车主在某修理厂对发动机大修；出厂时修理工发现变速杆在P位时无法挂入D位，车辆无法行驶。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p95:e1.  
- **has_diagnosis_step**: 用故障诊断仪HDS检测时发现节气门位置传感器信号不正常：怠速工况下正常开度应约为9%，而该车信号显示为37%，与正常信号相差很大。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p95:e1.  
- **has_finding**: 检测节气门位置传感器：正常情况下全闭时各接脚间阻值为1—3脚5.70kΩ、1—2脚5.66kΩ、2—3脚1.06kΩ；该车实测分别为1—3脚9.89kΩ、1—2脚9.98kΩ、2—3脚1.60kΩ。书中判断：发动机进气系统进水，水从节气门轴进入传感器内部，造成滑动电位计阻值变大。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p95:e1.  
- **has_note**: 书中对锁止机理的分析是：传感器的不良信号使自动变速器换档模式错乱；为保护自动变速器机械装置，ECM/PCM 发出信号，经多路控制装置控制钥匙联锁电磁阀，把变速杆锁在 P 位，不让车辆继续行驶，以此保护发动机与自动变速器总成。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p95:e1.  
- **has_outcome**: 更换节气门体总成后，故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p95:e1.  
- **has_symptom**: 车主反映：该车行驶中曾出现过变速器打滑，但发生时间不确定，一直没做彻底检查；最近一次高速行驶时，大量变速器油自变速器壳体上部的通气孔喷出，车辆无法继续行驶，被拖进修理厂。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p95:e2.  
- **has_finding**: 先检查变速器油，油中包含的杂质表明变速器内部已经严重烧蚀；分解变速器后发现油泵的主动齿轮和从动齿轮严重烧毁。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p95:e2.  
- **has_finding**: 分解变速器时还发现，有多个离合器摩擦片存在不同程度的烧蚀。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p95:e2.  
- **has_outcome**: 更换了变速器油泵、主阀体和已烧毁的摩擦片，并把变速器内部清洗干净，此后故障彻底排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p95:e2.  
- **has_symptom**: 车主进厂时反映的故障现象是：冷车状态下自动变速器工作一切正常；温度升到正常值后，行驶中一踩制动踏板发动机就抖动异常，严重时熄火。半年前该车曾烧蚀过自动变速器摩擦片，故障出现后去过几家修理厂、更换过若干部件，问题始终没有彻底解决。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p95:e3.  
- **has_diagnosis_step**: 先对制动系统与发动机做了全面检查和维护，相关疑点都排除了，故障依旧；再查自动变速器：变速器本身没有毛病，只是热车时其内部油温异常偏高。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p95:e3.  
- **has_finding**: 因为自动变速器靠散热器散热，便拆下散热器向自动变速器散热管吹气，发现管路有堵塞；随后用高压气体大力吹通，吹出许多污垢，直到散热管完全畅通。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p95:e3.  
- **has_outcome**: 最后上路试车，故障现象消除，一切正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p95:e3.  
- **has_note**: 书中的判断链条：自动变速器是靠散热器散热的，散热器散热管堵塞会使热车时油温异常升高；在变速器本身检查无问题的情况下，应排查并排除自动变速器油温过高的故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p95:e3.  
- **has_symptom**: 驾驶人反映：该车自动驱动桥传动轴上的半轴油封存在漏油，自动变速器无论挂前进档还是倒档都不能起步。此车曾在外厂拆检，更换过1、2、3、4档离合器片以及大修包、半轴油封；装复后出现1档升2档或2档降1档时振动过大，其余工况正常。修理工拔下液力变矩器壳体上那只黑色两孔插头后，换档居然正常，但没有倒档，起步也明显无力  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p96:e1.  
- **has_diagnosis_step**: 先读取自动变速器故障码：关闭点火开关，把HDS连接到驾驶室仪表板下方的诊断插头，打开点火开关后HDS没有故障码显示，说明自动变速器电控部分没有问题；再拔出自动变速器油尺检查油质和油量，发现油太脏，把油放出后发现其中有离合器磨削下来的粉末。再次询问驾驶人得知，该车自动变速器上次拆检后没有对变矩器进行彻底清洗，油中的粉末很可能是残留的烧损离合器磨削粉。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p96:e1.  
- **has_finding**: 再次拆检自动变速器并仔细检查：2档离合器压力开关没有问题，1—2档蓄压器弹簧正常、活塞运动自如，1—2档离合器相关元件都没有问题，最后发现阀体内的1—2档单向阀球槽孔被堵塞。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p96:e1.  
- **has_outcome**: 将阀体彻底清洗，用自动变速器换油机给自动变速器换油后装复；再次试车一切正常，故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p96:e1.  
- **has_note**: 维修小结：该车第一次拆检后没有彻底清洗，液压系统内残存离合器磨削粉及杂质，装复运行中这些粉末堵塞阀体液压通道，导致1—2档单向阀球卡滞、运动不通畅，1—2档离合器工作油压过高，从而出现换档振动过大。被拔掉的黑色两孔插头是换档控制电磁阀B的插头：插头拔掉后电磁阀B处于断开状态，而变速器在3档、4档以及2-3档、3-4档之间变换时该阀本来就不动作，因此在换档控制电磁阀A、C及相关系统正常时，车辆会以3档起步行驶并能在3-4档间正常换档，只是3档起步发动机负荷相对增大、起步无力；另外倒档时换档控制电磁阀D必须处于接通状态，插线被拔掉后自然没有倒档。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p96:e1.  
- **has_symptom**: 该车挂D位时车辆无法移动，踩加速踏板直到发动机转速达3000r/min以上时才能起步；起步后行驶正常，挂1档行驶也正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p96:e2.  
- **has_note**: 按变速器内部结构，书中给出六种可能原因：其一为单向离合器打滑；其二为1档离合器打滑，重点看离合器有无烧蚀、间隙是否过大；其三为1档离合器油压不足，重点看离合器密封圈与离合器毂是否损坏、管路是否堵塞或泄压；其四为1档蓄压器故障；其五为换档电磁阀故障；其六为换档阀机械卡滞之类的异常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p96:e2, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p97:e1.  
- **has_diagnosis_step**: 先做基本检查，包括自动变速器油和相关连接线路，未发现异常；再做失速测试，转速在3000r/min以上，高于规定标准值，说明自动变速器有故障；用HDS对换档电磁阀进行功能测试，各换档电磁阀均正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p97:e1.  
- **has_finding**: 测量1档离合器油压，油压一直显示为零；当发动机转速达到3500r/min时油压仅为800kPa，明显低于标准值（890～970kPa），据此判断故障存在于自动变速器内部。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p97:e1.  
- **has_finding**: 分解自动变速器后检查：离合器片之间没有烧蚀但出现缺油现象；离合器毂无裂纹；各相关密封圈未发现损坏；1档蓄压器正常；各换档机械阀移动顺畅、无卡滞。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p97:e1.  
- **has_finding**: 按图3-31所示在1档离合器辅助轴进油口处吹入高压压缩空气，以判断是1档离合器泄漏还是油管泄漏：吹入高压气体时离合器能正常结合，据此断定油压在进油口之前已经泄漏，造成油压过低。辅助轴进油口位于变速器端盖上，仔细检查发现该处弹簧A未装好，导致凸缘C未能正确压住密封圈E（图3-32），从而在该处出现油压泄漏，引起上述故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p97:e1.  
- **has_outcome**: 重新正确安装卡簧A，组装变速器后进行路试，加速良好，没有出现不良现象。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p97:e1.  
- **has_note**: 维修小结：进行变速器维修时，对变速器原理的了解，以及对路试、失速测试、油压测试、HDS数据流分析和HDS功能测试的运用，都有助于诊断；维修过程中要仔细检查每个零部件，从而发现故障部位。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p97:e1.  
- **has_symptom**: 该车装配K24A4发动机，当发动机转速为2000r/min、车速为60～80km/h时，偶尔感觉到车辆抖动。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p97:e2.  
- **has_diagnosis_step**: 对发动机点火系统（火花塞、点火线圈）做了检查，发现有一只点火线圈已经破裂。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p97:e2.  
- **has_finding**: 点火系统检查中发现故障件：其中一只点火线圈破裂。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p97:e2.  
- **has_outcome**: 更换原厂点火线圈后对车辆路试，发现情况有所好转，但是偶尔还会出现异常；该案例在本页（pdf 97）末尾被截断，后续诊断与最终处理结果在下一页（属下一章范围）。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p97:e2.  
- **has_diagnosis_step**: 第3步用HDS读取发动机与自动变速器的动态数据，发现锁止离合器在锁止期间存在打滑，打滑出现时发动机转速随之波动。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p98:e1.  
- **has_diagnosis_step**: 第4步按图3-33对锁止离合器做故障诊断：拔开换档电磁阀E的控制线路插头，使锁止离合器退出锁止状态，再次路试时故障现象反而消失，据此判定故障为锁止离合器工作不良。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p98:e1.  
- **has_note**: 书中注意事项提醒：拔开换档电磁阀E控制线路插头时故障灯会点亮，车辆同时失去倒档功能，检查完毕之后要清理故障码。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p98:e1.  
- **root_cause**: 本案例的故障点判定为锁止离合器工作不良（由断开换档电磁阀E插头后故障消失而断定）。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p98:e1.  
- **has_fix**: 处理措施：对换档电磁阀E进行清洗或更换，之后继续路试，故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p98:e1.  
- **has_note**: 维修小结建议：维修自动变速器时要使用故障诊断仪做故障检测以达到事半功倍的效果，并可借助自动变速器油压控制系统图更直观地了解液压控制原理。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p99:e1.  
- **has_symptom**: 该车行驶了1万km后出现换档迟钝，而且很难进入5档。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p99:e2.  
- **has_diagnosis_step**: 第1步利用HDS读取发动机、自动变速器系统，没有DTC显示。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p99:e2.  
- **has_diagnosis_step**: 第2步先对发动机燃油供给系统与点火系统做常规检查，并给燃油系统做了一次免拆清洗，但故障现象毫无改观。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p99:e2.  
- **has_finding**: 第3步使用HDS检查行驶数据流，把各个换档点与标准数据对比，发现各档换档点都有所推迟。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p99:e2.  
- **has_diagnosis_step**: 第4步曾怀疑自动变速器换档过迟是节气门体故障所致，于是更换节气门体后试车，故障仍然没有变化。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p99:e2.  
- **has_note**: 第5步查广州本田维修资料得知：广州本田生产的所有自动变速器都有坡度逻辑控制，它能有效减少上坡时的换档次数并扩大低档位范围，从而提高爬坡性能；下坡时则利用低档位来提高发动机制动性能（图3-34）。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p99:e2.  
- **has_note**: 第6步说明PCM会根据坡度的不同控制换档点变化，基本原则是：上坡时坡度越陡，低档位范围越大；下坡时坡度越陡，低档位范围也越大（图3-35、图3-36）。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p99:e2.  
- **has_note**: 注意框“坡度识别原理”：PCM对坡度的识别是依据TP、MAP、车速、发动机转速等参数综合判断的，判断时带有一些默认条件，条件变化会造成误判，例如默认发动机动力良好时，若动力不足就会被误判为爬坡；自动变速器数据中的“变速杆位置图号”参数指示PCM判断出的坡度，在HDS中有显示。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p100:e1.  
- **has_finding**: 第7步路试确认该车并没有爬坡，但PCM判断为坡度出错；与坡度判断相关的参数有TP、MAP、发动机转速、车速等，经检查这些传感器均正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p100:e1.  
- **has_finding**: 第8步对自动变速器做失速试验，失速转速为1800r/min，明显低于正常值，并且发动机动力不足。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p100:e1.  
- **has_finding**: 第9步对与发动机动力不足有关的部件逐一检查均未发现异常，最后发现排气管前端被异物堵塞。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p100:e1.  
- **root_cause**: 本案例故障点：排气管前端被异物堵塞使发动机动力不足，PCM的坡度逻辑据此把车辆误判为爬坡，换档点被推迟，最终表现为升档迟钝、难进5档。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p100:e1.  
- **has_fix**: 第10步更换三元催化转化器后，故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p100:e1.  
- **has_symptom**: 该车行驶了4万km后，在D位行驶时于1档换2档时变速器发生严重冲击，而其他档位工作正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p100:e3.  
- **has_diagnosis_step**: 第1步检查自动变速器油，发现油液有点发黑；询问车主得知该车很久未更换自动变速器油，将油液更换后试车，故障依旧。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p100:e3.  
- **has_diagnosis_step**: 第2步对自动变速器进行失速试验，没有发现异常情况。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p100:e3.  
- **has_finding**: 第3步测得1档离合器压力为850kPa、2档离合器压力为980kPa，都在规定的技术范围内；但从1档升到2档时压力突然下降，又很快恢复正常，说明换档阀存在卡滞故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p100:e3.  
- **has_diagnosis_step**: 第4步解体检查所有阀体，没有发现任何故障；1、2档离合器和蓄压器也均未发现异常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p100:e3.  
- **has_finding**: 第5步使用HDS的行车记录功能记录故障出现时的数据：1档升2档时发动机转速升高，主轴与副轴转速存在差异，说明1档升2档时出现了油压泄压。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p100:e3.  
- **has_diagnosis_step**: 第6步检查换档电磁阀、换档阀、离合器压力电磁阀A、离合器压力电磁阀B、1档蓄压器、2档蓄压器、1档离合器、2档离合器，没有任何异常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p100:e3.  
- **has_finding**: 第7步最后检查1档升2档的油路，发现2轴端部的端盖内部出现两道深深的沟槽（参见图3-37箭头所示），沟槽导致油压泄漏。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p101:e1.  
- **root_cause**: 本案例故障点为2轴端部端盖内部的两道深沟槽：升2档时油压经沟槽泄漏，造成1档升2档严重冲击。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p101:e1.  
- **has_fix**: 第8步更换2轴端部的端盖后，故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p101:e1.  
- **has_note**: 维修小结强调：维修自动变速器之前，首先要做失速试验、测量各档油压并使用诊断仪找出故障部位，然后才进行分解，不能盲目检修。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p101:e1.  
- **has_symptom**: 该车行驶7000km后出现故障：冷车状态下挂倒档一切正常，热车后再挂倒档却无法让车辆移动，而D位工作正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p101:e1.  
- **has_diagnosis_step**: 第1步使用HDS读取故障码，无任何显示。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p101:e1.  
- **has_diagnosis_step**: 第2步用HDS对自动变速器各个电磁阀逐一做功能测试，结果未发现任何不良。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p101:e1.  
- **has_finding**: 第3步对AT系统进行快摄，读取数据流发现CPCA指令和实际数值存在异常，为0.1A：说明CPCA在倒档时没有工作，只在半油压状态下才工作，全油压情况下又停止工作；PCM检测到CPCA的异常工作信号；在换档电磁阀A/B/E正常工作的情况下，倒档离合器仍然没有倒档油压。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p101:e1.  
- **has_finding**: 第4步对油压进行测试：其他档位油压正常，倒档时没有油压。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p101:e1.  
- **has_diagnosis_step**: 第5步怀疑PCM控制线路有故障，检查PCM插接器插头，端子无弯曲、断裂；第6步检查控制线路，也没有发现短路或断路的故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p101:e1.  
- **has_finding**: 第7步维修中偶然碰到自动变速器的线束插头，故障竟突然消失，可惜没过多久又再次出现。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p101:e1.  
- **root_cause**: 本案例故障点判定为线束插头接触不良：拔下AT变速器线束插头后发现连接插头有水迹，询问车主得知洗车时曾用高压水枪冲洗底盘，据此断定故障为线束插头接触不良所致。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p101:e1.  
- **has_fix**: 第9步如图3-38所示，使用电吹风和压缩空气将所有AT线束插头的水蒸气吹干，之后试车，故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p101:e1.  
- **has_note**: 维修小结提醒：冲洗车辆时切不可用高压水枪冲刷发动机室，水分一旦进入线束插头便会引发五花八门的偶发性故障；此车在热车时故障更明显，原因是温度高时插头内的水蒸气更容易蒸发，从而造成接触不良。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p101:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p102:e1.  
- **has_symptom**: 该车行驶了4万km后，行驶过程中出现由制动到车辆停止时发动机熄火的现象，但行驶中车辆提速和动力性良好。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p102:e1.  
- **has_finding**: 第1步先用HDS检查，无故障码；数据分析：空燃比A/F为0.00mA、空燃比为14.7、ST为0.98、HO2S(S2）为0.49V，各项数据正常；同等工况下进气系统检查也相对正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p102:e1.  
- **has_diagnosis_step**: 第2步检查各传感器数据，在发动机熄火时未发现异常，线路插头连接良好、电阻正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p102:e1.  
- **has_finding**: 第3步因怀疑锁止离合器分离不良，用HDS分析变速器相关数据（图3-39）：A/T换档电磁阀E打开时锁止离合器结合、关闭时分离，熄火以前其关闭指示正常；A/T离合器压力控制电磁阀A则负责锁止离合器的三种状态——不锁止、部分锁止、完全锁止，对应的输出电流曲线各不相同。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p102:e1.  
- **has_finding**: 数据中的ETR根据发动机转速和主轴转速计算锁止离合器的结合情况：档位控制在1档时为8%左右，随档位、车速提高而上升，指示锁止离合器锁止状态；而此时该数据突然上升至251%，主轴转速有轻微波动，导致发动机熄火。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p102:e1.  
- **has_diagnosis_step**: 第4步对A/T换档电磁阀E、A/T离合器压力控制电磁阀A进行功能测试和数据分析，结果正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p102:e1.  
- **has_finding**: 第5步清洗阀体后试车，故障依旧；就在发动机快要熄火之际，听到变速器内部传出“嗒、嗒”异响，于是怀疑锁止离合器分离不良或润滑不良。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p102:e1.  
- **root_cause**: 本案例故障点为变速器滤清器堵塞（案例标题及最终处理结果均指向滤清器堵塞，导致锁止离合器结合状态异常、制动停车时发动机熄火）。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p102:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p103:e1.  
- **has_fix**: 第6步重新更换自动变速器油及变速器滤清器后再测试（图3-40）：换上新滤清器后，换档控制降回1档时ETR数据也随之降到28%上下，主轴转速保持平稳无波动，发动机运行平顺，故障被彻底排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p102:e1.  
- **has_note**: 维修小结指出：使用HDS数据分析可以缩小故障范围、乃至找到故障点，从而避免无必要的拆装和更换，防止维修变得复杂、浪费时间却无法确定故障点。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p103:e1.  
- **captioned_as**: 书中图3-32的图题为“辅助轴进油口”（属实例5端盖泄漏部位示意，位于本页）；reader无图像输入，图形内容未目检。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p98:e2.  
- **captioned_as**: 书中图3-33的图题为“自动变速器油压控制结构图”，实例6第4步断开换档电磁阀E插头诊断时引用；reader无图像输入，图形内容未目检。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p98:e3.  
- **captioned_as**: 书中图3-34的图题为“爬坡性能”，实例7说明坡度逻辑控制时引用；reader无图像输入，图形内容未目检。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p99:e3.  
- **captioned_as**: 书中图3-35的图题为“上坡控制图”，实例7说明PCM按坡度控制换档点时引用；reader无图像输入，图形内容未目检。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p99:e4.  
- **captioned_as**: 书中图3-36的图题为“下坡控制图”，与图3-35一起说明PCM按坡度控制换档点；reader无图像输入，图形内容未目检。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p100:e2.  
- **captioned_as**: 书中图3-37的图题为“自动变速器端盖”，实例8第7步以图中箭头指示2轴端部端盖内的沟槽位置；reader无图像输入，图形内容未目检。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p101:e2.  
- **captioned_as**: 书中图3-38的图题为“处理线束插头水蒸气”，实例9第9步吹干插头水蒸气的操作示意；reader无图像输入，图形内容未目检。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p101:e3.  
- **captioned_as**: 书中图3-39的图题为“变速器相关数据”，实例10第3步用HDS分析变速器数据时引用；reader无图像输入，图形内容未目检。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p102:e2.  
- **captioned_as**: 书中图3-40的图题为“修复后变速器相关数据”，实例10更换滤清器后测试数据的对照图；reader无图像输入，图形内容未目检。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p103:e2.  
- **may_indicate**: 表3-3制动主缸一栏列出的可能原因：储液箱、储液箱节头或制动主缸体损坏或漏油；管路、储液箱软管和橡胶护圈及其接头损坏或漏油；制动主缸与助力器之间损坏或漏油等。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p103:e3.  
- **has_fix**: 表3-3制动主缸一栏的排除方法：先看储液盖旁是否出现油迹，如有则检查泄漏处并将其更换；再检查管路、储液箱软管和橡胶护圈及其接头有无损坏或破裂现象，如有则将其更换。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p103:e3.  
- **may_indicate**: 表3-3制动软管一栏列出的可能原因：管路接头和空心螺栓连接损坏或漏油；软管和管路扭结或损坏（原文表述为“软管和管路，同时检查是否扭结或损坏”）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p103:e3.  
- **has_fix**: 表3-3制动软管一栏的排除方法：检查管路是否膨胀、扭曲或弯曲，若是则将其更换。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p103:e3.  
- **may_indicate**: 表3-3卡钳一栏列出的可能原因：活塞密封损坏或漏油；空心螺栓连接损坏或漏油；排气螺钉损坏或漏油。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p103:e3.  
- **has_fix**: 表3-3卡钳一栏的排除方法：检查制动卡钳是否出现泄漏或卡滞的现象，如是则将其更换。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p103:e3.  
- **may_indicate**: 表3-3 ABS或VSA调制器控制装置一栏列出的可能原因：管路接头漏油或密封圈损坏；调制器控制装置内部故障等。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p103:e3.  
- **has_fix**: 表3-3 ABS或VSA调制器控制装置一栏的排除方法：对该控制装置进行测试，如有故障则更换新零件。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p103:e3.  
- **may_indicate**: 表3-3驻车制动器一栏列出的可能原因：驻车制动器调整不当。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p103:e3.  
- **has_fix**: 表3-3驻车制动器一栏的排除方法：检查驻车制动是否正常，如有异常应进行调整。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p103:e3.  
- **may_indicate**: 表3-3最后一栏（故障部位文字层作“制动皮”，按内容应为制动片）列出的可能原因：制动片严重磨损；制动片质量差等。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p103:e3.  
- **has_fix**: 表3-3最后一栏给出的排除方法：确认制动片是否为原厂件、是否已磨到极限，有异常就更换。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p103:e3.  
- **has_symptom**: 2008年款广州本田雅阁3.5L轿车做完4轮保养后，路试发现制动效果比以前更差，踩制动踏板时有僵硬的感觉。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p104:e1.  
- **has_diagnosis_step**: 第1步将车辆升起后用手转动4个车轮，未发现卡滞现象；同时检查制动管路，没有出现泄漏。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p104:e1.  
- **has_diagnosis_step**: 第2步因制动液刚更换且液位正常，于是怀疑制动系统内部进入了空气。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p104:e1.  
- **has_diagnosis_step**: 第3步拧松各卡钳的排气螺钉，对4个车轮执行排空操作。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p104:e1.  
- **has_fix**: 第4步重新添加制动液后进行路试，制动感觉正常，故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p104:e1.  
- **root_cause**: 故障点为制动管路内存在空气，导致制动不灵活、踏板发僵；书中强调更换制动管路或零部件时务必执行排空操作。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p104:e1.  
- **has_symptom**: 2006年款广州本田雅阁2.4L轿车在平地上拉起驻车制动后，车辆仍然可以被推动，属驻车制动系统故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p104:e1.  
- **has_diagnosis_step**: 第1～3步举升车辆后部并用安全架支撑在底盘大梁上；完全松开驻车制动拉杆；拆下中心控制台盖。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p104:e1.  
- **has_diagnosis_step**: 第4步将驻车制动拉杆拉动一个齿轮（图3-41）。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p104:e1.  
- **has_diagnosis_step**: 第5步按图3-42拧紧调节螺母（A），直到后轮转动时驻车制动带有一点轻微卡滞为止。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p104:e1.  
- **has_fix**: 第6步将驻车制动拉杆拉起至响6～7次后重新检查，驻车制动恢复正常，故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p104:e1.  
- **root_cause**: 故障点为驻车制动调整不当，需通过拧紧调节螺母重新调整驻车制动行程（案例标题即“驻车制动调整不当故障”）。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p104:e1.  
- **has_symptom**: 2007年款广州本田雅阁2.4L轿车遭水淹，维修后试车发现制动时没有助力，且制动不灵活。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p104:e1.  
- **has_diagnosis_step**: 第1步检查制动液和制动管路，没有泄漏，且制动液都已更换过，说明这部分没有故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p104:e1.  
- **has_diagnosis_step**: 第2步踩下制动踏板时感觉踏板位置有时偏高，于是重新排空，试车后故障依旧。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p104:e1.  
- **has_diagnosis_step**: 第3步检查助力泵真空软管、真空管路、单向阀、制动主缸等，均未发现异常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p105:e1.  
- **has_finding**: 第4步确认制动系统无异常后，用同一款车的真空助力泵替换试车，制动正常，据此判定真空助力泵有故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p105:e1.  
- **root_cause**: 故障点为真空助力泵损坏，导致制动时失去助力（通过同款件替换试车确认）。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p105:e1.  
- **has_fix**: 第5步更换真空助力泵后，故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p105:e1.  
- **has_symptom**: 2006年款广州本田雅阁2.4L轿车行驶了12万km，ABS故障指示灯点亮，急制动时ABS失效。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p105:e1.  
- **has_diagnosis_step**: 第1步先关掉点火开关，查看发动机舱盖下熔断器/继电器盒里的18号熔丝（20A），未见异常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p105:e1.  
- **has_finding**: 第2步用HDS将故障码清除后重新读取，显示DTC-54：失效保护继电器。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p105:e1.  
- **has_diagnosis_step**: 第3步查看电路图，确认8号端子是失效保护继电器的电源线，随后断开ABS调制器控制装置25芯插头。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p105:e1.  
- **has_finding**: 第4步按图3-43测量ABS调制器控制装置25芯插头8号端子与车身之间的电压，为12.3V，属正常电压，说明线路没有问题。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p105:e1.  
- **root_cause**: 故障点为ABS调制器控制装置本身：控制线路正常、插头无锈蚀或氧化，更换该控制装置后故障消失。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p105:e1.  
- **has_fix**: 第5～6步更换ABS调制器控制装置后清除故障码并路试，ABS工作正常；再用HDS读取故障码不再显示，故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p105:e1.  
- **has_symptom**: 2006年款广州本田雅阁2.4L轿车的ABS故障指示灯点亮。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p105:e1.  
- **has_finding**: 第1步用HDS读取ABS故障码，显示DTC-71：轮胎直径偏差。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p105:e1.  
- **has_diagnosis_step**: 第2步按故障码提示检查全部轮胎，尺寸都正确，并将轮胎压力调节到一致；清除故障码后路试复检，仍然显示DTC-71。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p105:e1.  
- **root_cause**: 故障点为4个车轮的轮速传感器安装不到位（安装不正确）：轮胎直径偏差信号来自轮速传感器，由此引发间歇性故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p105:e1.  
- **has_fix**: 第3步重新安装轮速传感器后路试，故障指示灯恢复正常，故障排除；维修小结提示维修ABS时应先弄清系统工作原理再分析，不能盲目检修。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p105:e1.  
- **has_symptom**: 2006年款广州本田雅阁2.4L轿车行驶了8.9万km后，ABS指示灯间歇性点亮，并伴随ABS工作不稳定的现象。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p105:e1.  
- **has_diagnosis_step**: 第1步将点火开关打开至ON（Ⅱ）位置。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p105:e1.  
- **has_finding**: 第2步用HDS检查DTC，显示DTC-83：ECM/PCM通信错误。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p106:e1.  
- **has_diagnosis_step**: 第3步用HDS清除DTC，关闭点火开关，再重新打开至ON（Ⅱ）位置准备复检。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p106:e1.  
- **has_finding**: 第4步复检仍显示DTC-83；检查VSA调制器控制装置37芯插头，端子无松动，G202搭铁也正常；换用运行良好的VSA调制器控制装置重新测试后，故障指示灯恢复正常，据此判定VSA调制器内部有故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p106:e1.  
- **root_cause**: 故障点为VSA调制器控制装置内部故障（通过替换良好件后故障灯恢复正常确认）。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p106:e1.  
- **has_fix**: 第5步更换VSA调制器后，故障彻底排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p106:e1.  
- **has_symptom**: 2008年款广州本田雅阁2.4L轿车，用户反映空调不制冷，此前因压缩机损坏已更换新压缩机总成。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p106:e1.  
- **has_finding**: 第1步连接空调压力表测量制冷系统压力，发现制冷剂不足。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p106:e1.  
- **has_diagnosis_step**: 第2步重新给空调系统加压到2.0MPa，保持30min左右，结果系统无泄漏。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p106:e1.  
- **has_diagnosis_step**: 第3步拆掉压力表接头，检查高、低压管气门芯的密封情况，未发现有泄漏。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p106:e1.  
- **has_finding**: 第4～5步拆下压缩机并取下电磁离合器检查：压缩机油不够且颜色发黑，离合器主动盘与从动盘之间可见烧损痕迹，说明离合器已明显打滑。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p106:e1.  
- **has_diagnosis_step**: 第6步更换压缩机离合器，并对整个空调系统做清洗（含冷凝器、蒸发器、膨胀阀及高低压管路），更换1个储液干燥罐后加注压缩机油约60mL，装复系统检漏无泄漏，然后抽真空。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p106:e1.  
- **has_finding**: 第7步起动发动机加注制冷剂：加完第1瓶时低压约0.1MPa、高压表显示0.3MPa；加完第2瓶时压缩机突然发出很大的排气声，发动机随之严重抖动，压缩机传动带也开始打滑。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p106:e1.  
- **has_finding**: 第8步观察压力表：低压约0.15MPa、高压0.5～0.6MPa，同时发动机熄火；仔细观察可见制冷剂从压缩机上盖的泄压阀排出。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p106:e1.  
- **has_diagnosis_step**: 第9～10步拆下压缩机上盖检查未发现异常；更换上盖后装车试压正常，再加注压缩机油并重新起动发动机加注制冷剂，结果上次的故障重现。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p106:e1.  
- **root_cause**: 故障点为高压侧异物堵塞：拆下冷凝器用压缩空气向内吹气，从冷凝器出口吹出1块黑色小塑料片，正是它造成压缩机至冷凝器间高压管路堵塞。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p106:e1.  
- **has_fix**: 第12步更换压缩机至冷凝器间的高压管，清洗冷凝器后重新加注压缩机油并添加700g制冷剂，此时低压表0.25MPa、高压表1.4MPa，故障彻底排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p106:e1.  
- **has_note**: 维修小结：充注一段时间后压缩机至冷凝器之间的实际压力已经很高，而高压表接口接在冷凝器到干燥罐之间的铝管上，读数并不是真实高压值；由于堵塞发生在接口之前，便出现冷凝器一端压力特高、另一端表显压力却不高的假象；压力达到一定程度后泄压阀开始泄压，离合器与空调传动带因压力过高而打滑，发动机因负荷过大而熄火。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p106:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p107:e1.  
- **has_symptom**: 2006年款广州本田雅阁2.4L轿车装有自动空调系统（具备故障自诊断功能），车主反映打开空调制冷开关时压缩机不能吸合，空调系统不制冷。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p107:e1.  
- **has_finding**: 第1步起动发动机并打开空调制冷开关，压缩机吸合一下便立即断开；散热风扇都能正常运转，但空调鼓风机只能高速运转。据此分析压缩机及其线路正常，疑点落在空调系统的控制部分：可能是输入空调控制器的传感器、开关或其线路有故障，也可能是空调控制器本身有故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p107:e1.  
- **has_diagnosis_step**: 第2步执行自诊断：点火开关置ON，温度调节键先转到MAX COOL位置、再转到MAX HOT位置，过1min后按住AUTO键，最后按下OFF键；结果系统温度显示屏上没有故障码，表明各传感器、开关及线路均无问题。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p107:e1.  
- **has_diagnosis_step**: 第3步针对鼓风机只有高速档、无低速档的现象，对照电路图检查鼓风机系统：断开空调控制器与功率晶体管两侧的线束插接器，接通点火开关后将功率晶体管线束侧插接器的3号端子搭铁，鼓风机立即高速运转（正常）；再测功率晶体管插接器4号端子与搭铁、以及1号端子和2号端子分别与空调控制器插接器6号端子、5号端子的导通性，也都正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p107:e1.  
- **has_finding**: 第4步恢复线路后起动发动机、开制冷开关，均匀转动鼓风机转速调节键，测得功率晶体管插接器2号端子的信号电压变化同样均匀，说明控制鼓风机转速的电压信号正常，问题疑似在功率晶体管上；因仓库无该型号备件而车主急用车，遂分别测量功率晶体管侧插接器1号、2号、4号端子与晶体管c、b、e极的导通性，发现2号端子与b极之间是断开的——仔细检查发现该2号端子与b极之间串联了一只2A的熔丝，且已烧断。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p107:e1.  
- **root_cause**: 故障点为功率晶体管插接器2号端子与晶体管b极之间串联的2A熔丝烧断，使空调控制器输出的鼓风机转速控制信号无法送达功率晶体管b极。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p107:e1.  
- **has_fix**: 更换烧断的熔丝并装复检查时拆下的部件后试车，鼓风机运转恢复正常，空调压缩机工作也正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p107:e1.  
- **has_note**: 维修小结：鼓风机转速调节键处于某一位置时，空调控制器会向功率晶体管b极输出对应的控制信号；由于b极与其插接器2号端子之间断路，晶体管收不到该信号，鼓风机便不能正常工作，并使功率晶体管插接器1号端子的电压持续保持在13.92V左右；该端子与PCM的6号端子相通，PCM随即切断空调压缩机和冷却风扇的控制电路，于是出现上述故障现象。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p107:e1.  
- **has_symptom**: 2008年款广州本田雅阁2.4L轿车空调制冷效果变差，并且出现间歇性的制冷。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p107:e1.  
- **has_finding**: 第1步将空调歧管压力表接到制冷管路的高、低压管上，测得低压为120kPa、高压为1350kPa，说明系统压力偏低。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p107:e1.  
- **has_diagnosis_step**: 第2步检查制冷管路，没有出现油迹、也没有管路松动的现象，说明制冷系统泄漏的可能性不大。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p107:e1.  
- **has_finding**: 第3步分析：空调间歇性制冷一般是系统低压保护开关在起作用——因压力过低，低压保护开关自动切断离合器的工作，使制冷系统呈间歇性工作。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p108:e1.  
- **root_cause**: 故障点为制冷剂量不足导致系统压力偏低，低压保护开关随之切断离合器，外在表现为间歇性制冷（书中未指明具体泄漏点）。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p107:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p108:e1.  
- **has_fix**: 第4步先放掉空调内的制冷剂，再次抽真空并加入450～500g制冷剂，之后制冷效果明显好转。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p108:e1.  
- **has_finding**: 第5步关闭所有车门窗，把温度计放入中央出风口，5min后温度计指示温度降到4℃，说明空调制冷正常，故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p108:e1.  
- **has_symptom**: 2008年款广州本田雅阁2.0L轿车行驶2万km，开空调时有时突然没有制冷效果，同时右前照灯自然点亮但远光灯亮度弱，仪表板上对应指示灯不显示，喷水器也不喷水。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p108:e1.  
- **has_finding**: 第1步用HDS读取故障码，显示：U0155（驾驶人侧MICU与仪表控制模块失去通信）、U1203（驾驶人侧MICU与乘客侧MICU失去通信）、U1202（乘客侧MICU与驾驶人侧MICU失去通信）、U0155（与仪表控制模块失去通信）、U1202（与驾驶人侧MICU失去通信）等与车身通信相关的故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p108:e1.  
- **has_diagnosis_step**: 第2步更换仪表和驾驶人侧MICU后检查，故障依旧。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p108:e1.  
- **has_diagnosis_step**: 第3步检查确认该车没有加装任何附加电子设备；第4步怀疑MICU遭电磁干扰，转而检查点火系统，其部件全部为原厂件。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p108:e1.  
- **has_diagnosis_step**: 第5步对各控制单元的连接插头逐一检查，没有发现接触不良或松动的现象。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p108:e1.  
- **has_finding**: 第6步测量B-CAN通信线路导通，并测得B-CAN基准电压为2.5V左右。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p108:e1.  
- **has_finding**: 第7步采用逐一隔离法：把车门多路控制器和HVAC控制单元、仪表、雨量传感器以及防起动控制单元逐个断开，断到HVAC控制单元时故障现象消失，据此判定故障在HVAC。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p108:e1.  
- **root_cause**: 故障点为HVAC控制单元：逐一断开各总线节点时只有断开它故障现象才消失，更换后故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p108:e1.  
- **has_fix**: 第8步更换HVAC控制单元并清除故障码，故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p108:e1.  
- **has_note**: 维修小结：总线通信类故障可分为四类——①HDS与车辆无法通信；②HDS与控制模块无法通信；③HDS通信正常但故障码显示有故障（如多个故障集中在同一个故障控制单元）；④MICU受点火的强电磁干扰等；一般采用逐一隔离的维修方法有助于确定故障部位。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p108:e1.  
- **has_symptom**: 2008年款广州本田雅阁2.4L轿车因空调不制冷入厂检修，充注完制冷剂后，压缩机仍然不吸合。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p108:e1.  
- **has_diagnosis_step**: 第1步起动发动机后按下空调面板的冷气开关，散热器后方的冷却风扇与冷凝器风扇都能随之运转，唯独压缩机不吸合。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p108:e1.  
- **has_finding**: 第2步检查压缩机电磁离合器继电器，短接其1号与2号端子时，离合器能够吸合。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p109:e1.  
- **has_finding**: 第3步在该继电器座上的3号与4号端子之间串接一只试灯检查，发现故障的直接原因在于发动机控制单元ECM/PCM没有执行吸合指令。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p109:e1.  
- **root_cause**: 故障点为ECM/PCM控制单元本身存在故障（位于前乘客脚底板下，经替换检查确认）。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p109:e1.  
- **has_fix**: 第5步换上新的ECM/PCM并完成匹配后，故障彻底排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p109:e1.  
- **has_symptom**: 2007年款广州本田雅阁2.4L轿车（配置K24A4发动机），因电池电量不足导致发动机无法起动。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p109:e1.  
- **has_diagnosis_step**: 第1步蓄电池刚更换才一周，说明蓄电池本身没有故障，判断可能存在蓄电池放电现象，于是对蓄电池进行漏电检查。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p109:e1.  
- **has_finding**: 第2步断开蓄电池负极，将万用表调到直流电流档测量车辆静态下的电流（图3-44），结果显示暗电流为2.82A，超出正常范围，说明蓄电池放电严重。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p109:e1.  
- **has_finding**: 第3步逐一断开熔丝并测量暗电流变化，以判断可能出现异常放电的用电设备；当断开发动机舱盖下熔断器/继电器盒内的12号熔丝（即压缩机熔丝）时，电流下降至0.09A（图3-45），该数值处于暗电流正常技术范围内，说明压缩机控制线路存在自放电故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p109:e1.  
- **root_cause**: 故障点为压缩机继电器处于常闭状态，导致压缩机自放电，并波及其他用电设备一起消耗蓄电池电量。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p109:e1.  
- **has_fix**: 第4步对压缩机供电电路检查后，更换压缩机继电器，故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p109:e1.  
- **has_symptom**: 2006年款广州本田雅阁2.4L轿车压缩机能正常起动，但空调不凉，且冷凝器风扇不工作。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p109:e1.  
- **has_diagnosis_step**: 第1步先查发动机舱盖下熔断器/继电器盒中的9号熔丝（20A）与30号熔丝（7.5A），两者均正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p109:e1.  
- **has_diagnosis_step**: 第2步拆下冷凝器风扇继电器进行测试，没有发现异常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p109:e1.  
- **has_finding**: 第3步按图3-46测量冷凝器风扇继电器4P插头1号端子与车身之间的电压，为12V（本页文字到此为止，后续判断、故障点与处理位于 page:110，超出本抽取范围）。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p109:e1.  
- **captioned_as**: 书中图3-41的图题为“驻车制动拉杆”，驻车制动调整案例第4步拉动拉杆时引用；reader无图像输入，图形内容未目检。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p104:e2.  
- **captioned_as**: 书中图3-42的图题为“驻车制动调节螺母”，同案例第5步拧紧调节螺母（A）时引用；reader无图像输入，图形内容未目检。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p104:e3.  
- **captioned_as**: 书中图3-43的图题为“测试ABS调制器控制装置8号端子电压”，ABS失效保护继电器案例第4步测25芯插头8号端子电压时引用；reader无图像输入，图形内容未目检。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p105:e2.  
- **captioned_as**: 书中图3-44的图题为“检查蓄电池放电操作”，压缩机异常放电案例第2步测静态暗电流时引用；reader无图像输入，图形内容未目检。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p109:e2.  
- **captioned_as**: 书中图3-45的图题为“检查暗电流的操作”，同案例第3步断开12号熔丝后暗电流降至0.09A时引用；reader无图像输入，图形内容未目检。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p109:e3.  
- **has_step**: 第4步：按图3-47用跨接线把冷凝器继电器插座短接后冷凝器风扇仍不转，据此判断继电器2号端子通往冷凝器风扇的电路存在断路或短路。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p110:e1.  
- **has_step**: 第5步：断开冷凝器风扇2P插头，把试灯一端接蓄电池负极、另一端接风扇2号端子，试灯正常点亮说明电源线路正常，可能是1号端子搭铁故障或电动风扇故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p110:e1.  
- **has_step**: 第6步：按图3-48用万用表测冷凝器风扇插头1号端子与车身之间导通，说明1号端子的车身搭铁没有故障，故障只可能存在于冷凝器风扇电动机。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p110:e1.  
- **root_cause**: 第7步进一步确认：给冷凝器风扇电动机2号端子接蓄电池正极、1号端子接蓄电池负极，电动机没有任何反应，确定故障点在冷凝器风扇电动机。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p110:e1.  
- **has_fix**: 第8步：换上新的冷凝器风扇电动机，随后起动发动机并开启空调，制冷系统工作恢复正常，故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p110:e1.  
- **has_symptom**: 2007年款广州本田雅阁2.4L轿车刚开启空调时一切正常，使用一段时间后制冷效果变差，检查发现冷凝器烫手、散热效果变差。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p110:e1.  
- **has_step**: 第1步：检查冷凝器发现很脏、灰尘很多，先用自来水把冷凝器上的灰尘清理干净。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p110:e1.  
- **has_step**: 第2步：重新开空调后制冷效果有所变化，说明故障由冷凝器散热不好导致；再查散热系统发现冷凝器风扇一直在低速运转，故障点明确为冷凝器风扇系统。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p110:e1.  
- **has_step**: 第3步：检查发现仪表熔断器/继电器盒内30号熔丝没有异常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p110:e1.  
- **has_step**: 第4步：怀疑风扇控制继电器故障，将其更换后故障依旧。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p110:e1.  
- **has_step**: 第5-6步：把点火开关置于ON（Ⅱ）位置，按图3-49用万用表测得风扇继电器5号端子对车身搭铁电压为12.5V。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p110:e1.  
- **has_step**: 第7步：关闭点火开关，按图3-50检查风扇控制继电器2号端子与车身之间导通，说明风扇继电器的车身搭铁导线良好。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p110:e1.  
- **has_step**: 第8步：按图3-51测量风扇控制继电器的3号端子与散热器风扇继电器的4号端子，两者之间不导通，说明散热风扇继电器通往ECM/PCM的E7端子的控制线路存在断路。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p110:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p111:e1.  
- **has_fix**: 第9步：拆下ECM/PCM后找到E7端子导线，发现该导线连接松动，重新处理后空调系统不再出现工作一段时间后制冷效果变差的故障，风扇也恢复正常工作。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p111:e1.  
- **root_cause**: 故障点为ECM/PCM的E7端子连接导线松动，造成风扇控制继电器3号端子至散热器风扇继电器4号端子的控制线路断路，冷凝器风扇无法进入高速运转。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p111:e1.  
- **has_symptom**: 2006年款广州本田雅阁2.4L轿车已运行12万km，某天打开音响没有反应，用随车附带的音响防盗码解锁后装入CD片，显示屏出现CDPEO字样，2s后自动退片。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p112:e2.  
- **has_note**: 背景说明：本田车系音响大多设有防盗码，液晶板上有ANTITHEFT（防盗）字样，其下方附近的红色指示灯不停闪烁以示该音响带防盗码；防盗码一般由5位数字组成，正确输入5个数字并听到提示音后即可使用音响。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p112:e2.  
- **has_step**: 第1-2步：检修电气故障时曾误将音响熔丝拆除，电气故障修好后音响因断电而自锁；自锁后必须输入随车密码卡片上的防盗密码，新款本田雅阁的密码由4位1～6的自然数组成。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p112:e2.  
- **has_step**: 第3步：把防盗卡片上的密码1342顺序输入，听到提示音后打开音响并放入CD片，屏显CDPEO字样、2s后自动退片；该现象说明激光头没有读到CD片，据此判定为CD激光头故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p112:e2.  
- **root_cause**: 故障点为CD机激光头表面太脏，导致激光头读不到碟片。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p112:e2.  
- **has_fix**: 第4-5步：将音响解体，用丝绸和酒精把激光头擦拭干净，装复后试验音响一切正常，故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p112:e2.  
- **has_symptom**: 2008年款广州本田雅阁2.0L（带导航系统）轿车行驶了5万km，打开音响系统没有任何反应，无信息显示并且没有声音。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p112:e2.  
- **has_step**: 第1-3步：把点火开关转到LOCK（0）位置；先查电源系统，发动机舱盖下熔断器/继电器盒内15号（10A）熔丝与驾驶人侧仪表板下熔断器/继电器盒内18号（7.5A）熔丝均无异常；拆下导航单元检查插接器插头完好、没有松脱。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p112:e2.  
- **has_step**: 第4-5步：断开音响系统插接器插头A（24P），把点火开关转到ON（Ⅱ）位置，按图3-52用万用表分别测得A（24P）14号、24号端子对车身搭铁电压为12.4V，说明电源供给正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p112:e2, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p113:e1.  
- **has_step**: 第6步：按图3-53检查音响系统插接器A（24P）12号端子对车身搭铁电压，正常时应低于0.5V，而实测值与标准值不符，说明12号端子线路存在故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p113:e1.  
- **root_cause**: 第7步：查音响系统插接器A（24P）12号端子的连接线路图，得知该端子的搭铁点为G401，现场检查发现G401连接松动、甚至接近松脱。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p113:e1.  
- **has_fix**: 把G401搭铁点重新紧固后故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p113:e1.  
- **has_symptom**: 2008年款广州本田雅阁2.4L（带导航系统）轿车行驶了7.5万km，早上打开音响系统，音响界面显示正常但没有声音。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p113:e1.  
- **has_step**: 第1-3步：点火开关转到ON（Ⅱ）位置并确认音量按钮设置在合适位置；进入扬声器检查模式的方法：点火开关ON（Ⅱ）且音响关闭时按住1号和3号按钮，同时把VOL PUSH PWR旋钮推至ON位置，松开按钮即进入该模式。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p113:e1.  
- **has_step**: 第3-4步：按下SKIP按钮后按SPKFR-L→SPKFR-R→SPKRR-R→SPKSUBW→SPKRR-L→SPKALL的顺序测试扬声器，均没有声音，说明扬声器不可能全部损坏，而且系统没有音频信号；关闭音响单元或把点火开关转到LOCK（0）位置时，扬声器检查模式终止。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p113:e1.  
- **has_step**: 第5-6步：查音响控制线路得知立体声放大器插接器B18号端子是立体声放大器的电源端子；按图3-54测得立体声放大器插接器B（18针）18号端子与车身搭铁之间没有电压，说明乘客侧仪表板下熔断器/继电器盒内15号（20A）熔丝到立体声放大器插接器B18号端子之间的线束存在断路。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p113:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p114:e1.  
- **has_fix**: 第7步：检查15号熔丝正常；对18号端子的白色导线仔细检查，发现从仪表板下熔断器/继电器盒接往立体声放大器18号端子的白色导线已经断开，重新连接并包扎好后故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p114:e1.  
- **has_note**: 维修小结：维修汽车音响系统时借助电路图做故障分析，可以更快找出故障点并有效排除故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p114:e1.  
- **has_symptom**: 2008年款广州本田雅阁3.5L轿车（配置J35Z2发动机）行驶了8.5万km，发现音响/导航开关面板的按钮指示灯没有显示。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p114:e1.  
- **has_step**: 第1步确认故障：把点火开关转到ON（Ⅱ）位置、组合灯开关转到驻车灯位置，按下音响/导航开关后面板指示灯无显示，而与音响/导航开关无关的其他按钮指示灯都正常点亮。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p114:e1.  
- **has_step**: 第2-3步：点火开关转到LOCK（0）位置，断开音响/导航开关面板24针插接器与仪表控制单元32针插接器；查线路图得知指示灯控制与仪表控制单元有关；按图3-55测量，面板24针12号端子与仪表控制单元32针1号端子之间导通，而面板24针11号端子与仪表控制单元32针2号端子之间不导通，说明这两个端子之间的线路断路。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p114:e1.  
- **root_cause**: 故障点：用抽取法抽取该回路的橙色导线时很容易就能抽出，说明这根橙色导线已经断路；断路点位于音响/导航开关面板24针插接器11号端子与仪表控制单元32针插接器2号端子之间。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p114:e1.  
- **has_fix**: 第4步：把断路的橙色导线重新连接并用绝缘胶布包扎好，故障彻底排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p114:e1.  
- **has_symptom**: 2007年款广州本田雅阁3.0L轿车在行车过程中SRS指示灯突然点亮。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p115:e1.  
- **has_finding**: 第1步：用HDS读取故障码，显示DTC 41-11，含义为左前碰撞传感器无信号。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p115:e1.  
- **has_step**: 第2-3步：关闭点火开关，检查SRS控制单元与发动机室线束2P插接器和左前碰撞传感器之间的线束连接正常；随后断开蓄电池负极并等待3min以上（注意：断开蓄电池之前必须记住音响的所有密码设置）。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p115:e1.  
- **has_step**: 第4步：断开左前碰撞传感器2P插头与SRS控制单元28P插头，按图3-57用万用表测得SRS控制单元28P插头15号端子与27号端子之间为断路，说明这两根导线之间不存在短路故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p115:e1.  
- **root_cause**: 第5步：左前碰撞传感器没有信号，而线路检查没有异常，据此判定故障在左前碰撞传感器本身，将其更换。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p115:e1.  
- **has_fix**: 第6步：重新接好蓄电池负极与连接插头，并清除故障码（换件后的指示灯验证步骤在下一页，超出本范围）。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p115:e1.  
- **has_note**: 检查SRS控制单元的注意事项之一：车辆发生碰撞使气囊引爆膨开后，该车的SRS控制单元不能继续使用。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p114:e1.  
- **has_note**: 检查SRS控制单元的注意事项之二：连接或拆下SRS控制单元上的插接器插头时，应先把SRS控制单元安装固定好再进行操作，否则防护传感器起不到防护作用。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p114:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p115:e1.  
- **has_note**: 检查SRS控制单元的注意事项之三：拆卸SRS控制单元之前，必须先把点火开关转到OFF位置，并在拆下蓄电池负极电缆端子3min以上之后才开始作业。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p115:e1.  
- **has_note**: 检查插接器与线束的注意事项：安装转向盘时位置必须正确（装在转向柱管上）并使螺旋弹簧处于中间位置，否则会导致螺旋电缆脱落或发生故障；SRS线束套在特殊颜色（一般为黄色）的塑料波纹管内并与车身线束和地板连成一体，所有线束插接器也用特殊颜色（一般为黄色）以便区分，事故造成SRS线束脱开或插接器破损时应更换新导线；禁止维修SRS导线或对其修改；安装线束时确保导线、插头不被其他零部件挤压。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p115:e1.  
- **may_indicate**: 表3-4中故障现象为整个音响系统无法工作时列出的可能原因与主要部件共5项：音响装置插接器连接不良或插头损坏、音响装置故障、汽车导航故障（带音响系统）、音响熔丝烧断、音响电源线束断路或短路。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p111:e2.  
- **may_indicate**: 表3-4中故障现象为所有扬声器无声音时列出的可能原因与主要部件共5项：扬声器故障、音频放大器故障、音频放大器与扬声器之间的线束断路或短路、音频放大器与汽车导航装置之间的线束断路或短路、音响/汽车导航装置或音响功放的连接插头连接不良或损坏。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p111:e2.  
- **may_indicate**: 表3-4中故障现象为扬声器破声或音质差时列出的可能原因与主要部件共5项：扬声器故障、扬声器安装不正确、音频装置故障、汽车导航装置故障（带音响系统）、车门饰板或组件振动。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p111:e2.  
- **may_indicate**: 表3-4中故障现象为收音机发出噪声时列出的可能原因与主要部件共8项（跨页续表）：车辆上的电器系统发出噪声、蓄电池故障、充电系统故障、音响装置故障、天线插头连接不良、天线馈线故障、广播电台无线电电波恶劣条件的电子干扰、天线安装松动。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p111:e2, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p112:e1.  
- **may_indicate**: 表3-4中故障现象为无线接收频率错乱时列出的可能原因与主要部件共3项：广播电台无线电电波恶劣条件的电子干扰、音频装置故障、汽车导航装置故障（带音响系统）。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p112:e1.  
- **may_indicate**: 表3-4中故障现象为音响CD跳音时列出的可能原因与主要部件共3项：音响设备出现故障、CD存在破裂、严重弯曲、边缘粗糙、刮花、脏污等故障、音响设备安装不正确。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p112:e1.  
- **captioned_as**: 书中图3-46的图题为“检查冷凝器风扇继电器插座1号端子”，冷凝器风扇电路故障案例中检测继电器插座1号端子的步骤引用该图；reader无图像输入，图形内容未目检。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p110:e2.  
- **captioned_as**: 书中图3-47的图题为“使用跨接线将继电器短接”，冷凝器风扇电路故障案例第4步短接冷凝器继电器插座时引用；reader无图像输入，图形内容未目检。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p110:e3.  
- **captioned_as**: 书中图3-48的图题为“检查冷凝器1号端子与车身搭铁”，冷凝器风扇电路故障案例第6步检测风扇插头1号端子与车身导通时引用；reader无图像输入，图形内容未目检。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p110:e4.  
- **captioned_as**: 书中图3-49的图题为“测量风扇继电器5号端子与车身搭铁电压”，冷凝器风扇高速电路故障案例第6步测5号端子电压时引用；reader无图像输入，图形内容未目检。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p110:e5.  
- **captioned_as**: 书中图3-50的图题为“测量风扇控制继电器2号端子与车身搭铁”，冷凝器风扇高速电路故障案例第7步检查2号端子搭铁时引用；reader无图像输入，图形内容未目检。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p111:e3.  
- **captioned_as**: 书中图3-51的图题为“测量风扇控制继电器3号端子与散热器风扇继电器4号端子导通情况”，冷凝器风扇高速电路故障案例第8步测两端子导通时引用；reader无图像输入，图形内容未目检。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p111:e4.  
- **captioned_as**: 书中图3-52的图题为“检查音响系统的连接插头A（24P）14号、24号端子电压”，音响电源开关无法打开案例第5步测电压时引用；reader无图像输入，图形内容未目检。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p113:e2.  
- **captioned_as**: 书中图3-53的图题为“检查音响系统的连接插头A（24P）12号端子电压”，音响电源开关无法打开案例第6步检查12号端子时引用；reader无图像输入，图形内容未目检。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p113:e3.  
- **captioned_as**: 书中图3-54的图题为“立体声放大器插接器B（18针）插头”，音响喇叭无声音案例第6步测18号端子电压时引用；reader无图像输入，图形内容未目检。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p113:e4.  
- **captioned_as**: 书中图3-55的图题为“音响/导航开关与仪表控制单元连接端子”，面板按钮指示灯不工作案例第3步测两端子导通时引用；reader无图像输入，图形内容未目检。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p114:e2.  
- **captioned_as**: 书中图3-56的图题为“SRS故障诊断流程”，第七节以该流程图给出SRS故障诊断步骤；reader无图像输入，流程图内容未目检。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p115:e2.  
- **captioned_as**: 书中图3-57的图题为“检查SRS控制单元15号与27号端子之间导通情况”，左前碰撞传感器故障案例第4步测28P插头两端子时引用；reader无图像输入，图形内容未目检。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p115:e3.  
- **has_step**: 第7步：点火开关置于ON（Ⅱ）后观察SRS指示灯，灯点亮约6s即熄灭且之后不再点亮，据此确认故障已经排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p116:e1.  
- **has_note**: 本案例维修小结：维修安全气囊时须严格按维修注意事项操作，防止安全气囊意外爆炸；检修电路时应借助电路图进行分析。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p116:e1.  
- **has_symptom**: 2006年款广州本田雅阁2.4L轿车已行驶12万km；车主说该车右前翼子板曾发生碰撞但当时安全气囊没有故障，做钣金维修后又行驶了约一个月，SRS故障指示灯点亮。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p116:e1.  
- **has_step**: 第1步：结合车主反映的右前翼子板维修经历，重点检查右前碰撞传感器及其相关连接线路，未发现异常现象。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p116:e1.  
- **has_finding**: 第2步：用HDS读取故障码，读出的故障码之一是DTC 42-29，含义为右前碰撞传感器内部故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p116:e1.  
- **has_finding**: 第2步读出的另一个故障码是DTC 51-20，含义为SRS控制单元故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p116:e1.  
- **has_step**: 第3步：先把右前碰撞传感器换新，故障依旧存在，说明原来的传感器并没有问题。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p116:e1.  
- **root_cause**: 故障点为SRS控制单元本身故障（换传感器无效后锁定，更换控制单元并匹配后故障消除）。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p116:e1.  
- **has_fix**: 第4步：更换SRS控制单元，清除故障码并完成相关程序匹配后起动发动机，SRS指示灯点亮、6s后熄灭，故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p116:e1.  
- **has_note**: 本案例维修小结：检修SRS时采用换件对比的方法检查，有时可以明显提高维修效率。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p116:e1.  
- **has_symptom**: 2008年款广州本田雅阁3.5L轿车行驶8.2万km；车主把安全带搭扣扣好后SRS故障指示灯一直点亮，把搭扣解开之后指示灯也不再熄灭。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p116:e1.  
- **has_step**: 第1步：按故障表现判断，故障大致范围是左侧座椅安全带搭扣开关或者其相关线路存在断路、短路或接触不良。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p116:e1.  
- **has_step**: 第2步：用HDS读取故障码，没有读出任何故障码。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p116:e1.  
- **has_step**: 第3步：针对卡扣线路重点检查，先关闭点火开关并断开左侧座椅安全带搭扣开关3P插头（图3-58），再用万用表测试：扣上左侧安全带时1号与3号端子间电阻为1Ω，属正常；解开安全带时1号与3号端子间为断路，说明该搭扣开关本身没有故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p116:e1.  
- **has_step**: 第4步：按图3-59检测3号端子与车身搭铁之间的线路，发现有断路异常；对照电路图得知G601是安全带搭扣开关线路的搭铁点。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p116:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p117:e1.  
- **root_cause**: 故障点：拆开地板线束后发现地板下方的G601搭铁点松动——此前维修人员随手找了一个螺栓装在该搭铁点上，车辆在受冲击的过程中使螺栓松脱。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p117:e1.  
- **has_fix**: 换用良好的螺栓把G601搭铁点重新紧固后，故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p117:e1.  
- **has_symptom**: 2007年款广州本田雅阁2.4L轿车的SRS故障指示灯点亮。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p117:e1.  
- **has_finding**: 第1步：用HDS读取SRS故障码，显示DTC 44-1x，含义为右碰撞传感器无信号。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p117:e1.  
- **has_step**: 第2步：把点火开关关闭，断开蓄电池负极导线并等待3min。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p117:e1.  
- **has_step**: 第3步：按图3-60检查右前碰撞传感器，拔开其插头时看到内部端子已经断开，据此判定该传感器已损坏。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p117:e1.  
- **root_cause**: 故障点为右前碰撞传感器损坏，其插头内部端子断开导致无信号。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p117:e1.  
- **has_fix**: 第4步：更换右前碰撞传感器并清除故障码，点火开关转到ON（Ⅱ）位置后指示灯点亮、6s后熄灭，SRS指示灯显示正常，故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p117:e1.  
- **has_symptom**: 2005年款广州本田雅阁2.4L轿车的遥控器功能出现异常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p117:e1.  
- **has_step**: 第1步功能检查：用遥控器开锁或闭锁时转向灯不闪烁，但遥控开锁、闭锁车门的功能都正常；正常情况下无论用遥控器还是驾驶人侧锁芯开关操作闭锁、开锁，转向灯都会以不同次数闪烁来响应，以此表明安全报警系统起作用——开锁时闪1次、闭锁时闪3次；转向灯不闪即说明安全报警系统未能进入警戒状态，仪表板上的红色安全报警灯也不闪；用钥匙从驾驶人侧锁芯闭锁车门时转向灯正常闪3次、报警灯也正常闪亮，但用钥匙开锁时转向灯没有响应。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p117:e1.  
- **has_step**: 第2步：把锁芯开关插头拔掉使其不起作用，此后遥控器依然不能让安全系统正常工作。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p117:e1.  
- **has_step**: 第3步：测试钥匙及遥控器开关电动车窗的功能——用遥控器连按两次开锁键并保持时，四门车窗都能正常下降；而闭锁时车窗不能上升。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p117:e1.  
- **has_step**: 第4步：用钥匙闭锁时能进入防盗警戒状态、但不能让车窗上升，据此确定锁芯开关没有问题；其他位置的开关应当也没有问题——假如其中任何一个开关有故障，用钥匙闭锁车门同样进不了警戒状态；这样一来，与遥控器及左前锁芯有关的装置只剩下车门多路控制装置（该装置与电动车窗开关做成一体）。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p117:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p118:e1.  
- **root_cause**: 第5步：换用同一年款的车门多路装置做替换试验，锁芯闭锁、开锁功能恢复正常，遥控器自动开关窗的功能同样恢复正常，由此判定车门多路控制单元本身存在故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p118:e1.  
- **has_fix**: 第6步：更换新的部件，并对遥控器与新的接收单元重新匹配之后，故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p118:e1.  
- **has_symptom**: 2008年款广州本田雅阁2.0L轿车停放一晚后，第二天早上钥匙遥控失效、无法进入车辆；改用机械钥匙打开车门时车辆报警，并且不能起动发动机。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p118:e1.  
- **may_indicate**: 书中为该案例列出的故障原因共3项：遥控接收器故障、发动机电脑故障、多路控制系统故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p118:e1.  
- **has_step**: 第1步：用本田专用诊断仪读取故障码，系统显示正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p118:e1.  
- **has_step**: 第2步：对照电路图（图3-61）梳理防盗通信链——发动机防盗控制单元经S-NET与驾驶人侧MICU多路控制器内集成的防起动进入控制单元通信，再经S-NET与发动机控制单元建立通信，成功之后发动机才可以正常起动。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p118:e1.  
- **has_step**: 第3步：拆下发动机多路控制器，在拆卸过程中发现其内部插头触点严重腐蚀，并且出现锈蚀现象。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p118:e1.  
- **has_step**: 第4步：把多路控制器中锈蚀的部位清洁干净并重新连接，之后偶尔能起动车辆，但很快就会熄火，再次陷入无法起动的状态。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p118:e1.  
- **root_cause**: 故障点在多路控制器：其内部插头触点严重腐蚀、锈蚀，使防盗S-NET通信异常，导致遥控失效且发动机无法起动。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p118:e1.  
- **has_fix**: 第5步：更换多路控制器并使用HDS进行匹配，故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p118:e1.  
- **has_note**: 本案例维修小结：2008年款雅阁的防盗控制单元与多路控制系统联系密切，更换MICU时必须先做匹配，系统才能正常工作。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p118:e1.  
- **has_symptom**: 2008年款广州本田雅阁3.5L轿车行驶9.2万km；起动发动机时能正常起动，但很快就熄火，之后便无法起动。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p118:e1.  
- **has_finding**: 第1步：先用HDS读取故障诊断码，显示DTC U1280，含义为通信总线故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p118:e1.  
- **has_step**: 第2步：点火开关转到LOCK（0）位置，随后逐一断开各单元插接器做隔离排查——包括智能ECU的B（32针）插接器、车门多路控制单元37针插头、音响单元B（20针）插接器、发动机防盗锁止无钥匙控制单元7针插头、乘客侧MICU所在仪表板下熔断器/继电器盒的A（38针）插接器、气温控制单元B（12针）插接器、前照灯调平控制单元16针插头以及仪表控制单元32针插头；每单独断开其中一个单元，依然显示DTC U1280。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p118:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p119:e1.  
- **has_step**: 第3-4步：点火开关保持在LOCK（0）位置，断开驾驶人侧仪表板下熔断器/继电器盒的插接器P（20针）。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p119:e1.  
- **has_step**: 第5步：按图3-62检查插接器P（20针）5号与6号端子之间导通，说明B-CAN线束的两根导线之间发生了短路。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p119:e1.  
- **root_cause**: 故障点：拆下驾驶人侧仪表板下熔断器/继电器盒的插接器P插头，找出5号端子的蓝色导线与6号端子的粉红色导线，顺着这两根导线一路检查，发现两者绝缘层都有磨损痕迹，导致B-CAN两根导线相互短路。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p119:e1.  
- **has_fix**: 第6-7步：把磨损的两根导线分开、用胶布包扎好，再用HDS把故障码清除后发动机起动正常，故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p119:e1.  
- **has_symptom**: 2005年款广州本田雅阁2.4L轿车，车主反映用灯光开关关不掉远光灯，最后只好把前照灯熔丝拔掉。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p119:e1.  
- **has_step**: 第1步：把熔丝重新插上后前照灯并不点亮；把灯光开关开到远光位置后，再操作灯光开关又无法关闭。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p119:e1.  
- **has_step**: 第2步：查阅前照灯控制线路图后得知，这个前照灯控制开关与多路控制系统相关联；换用运行良好的MICU替换后前照灯控制正常，说明多路控制发生了故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p119:e1.  
- **root_cause**: 故障点为车内多路控制部分（MICU）故障，致使远光灯无法通过灯光开关关闭。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p119:e1.  
- **has_fix**: 第3步：更换多路控制器后，故障现象彻底排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p119:e1.  
- **has_symptom**: 2011年款广州本田雅阁2.0L轿车行驶6.7万km后，怠速或行驶约10min便会出现仪表闪烁；故障出现时，左侧车窗升降开关灯、空调与CD控制面板的指示灯以及驾驶人侧迎宾踏板灯也跟着一起闪烁。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p119:e1.  
- **has_step**: 第1步：询问车主后了解到该车近期加装过导航和迎宾踏板，据此初步判断故障与加装有关。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p119:e1.  
- **has_step**: 第2步：由于迎宾踏板灯也在闪烁，先断开迎宾踏板线路，故障没有消除；再检查迎宾踏板线束走向，发现其连接的是驾驶人侧车门线束；断开该线束插头后故障消失，据此判定故障在驾驶人侧车门线束与驾驶人侧MICU之间的线路上。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p119:e1.  
- **root_cause**: 故障点：检修发现驾驶人侧MICU的B-CAN端子P6插孔变形，造成接触不良；推测是加装迎宾踏板时重新装配插接器发生错位，把P6的插孔压变形所致。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p119:e1.  
- **has_fix**: 第4步：把MICU的B-CAN端子插孔修复之后，故障彻底排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p120:e1.  
- **has_symptom**: 2008年款广州本田雅阁2.0L轿车行驶27500km；约一个月前曾因用钥匙开左前门时中控功能不起作用而换过门锁块（电动锁与机械锁做成一体），换锁后工作正常，但此后一个月内两次出现左前门锁无法打开——两次都是车主把车门落锁后调低驾驶人座椅靠背小睡，醒来再按遥控器开锁键或左前门内侧的中控锁开关，都无法让左前门提钮上升到开锁位置，其余三门能正常开锁，只能从右前门下车。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p120:e1.  
- **has_step**: 第1步：拆开左前门内饰板后，先按下门提钮、拉动一下门内手抠，再用手向上拔提钮，结果提钮拉不起来。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p120:e1.  
- **has_step**: 第2步：在车外用钥匙多次旋转左前门锁并拉动门外把手，门提钮才上升到开锁位置。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p120:e1.  
- **has_step**: 第3步：拆下锁块仔细检查，没有发现发卡之处，装复后故障依旧；经过反复多次试验终于查明原因——锁块与门外拉手之间的挂钩角度不对，挂钩与锁块之间摩擦力随之增大，门内手抠的拉索无法回位，于是门锁打不开。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p120:e1.  
- **root_cause**: 故障点为锁块与门外拉手之间的挂钩角度不对，摩擦力过大使门内手抠的拉索无法回位。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p120:e1.  
- **has_fix**: 第4步：拆下挂钩调整角度，装复后工作正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p120:e1.  
- **has_note**: 本案例维修小结：更换配件时应注意细节，每次作业完毕要自检自查；排除偶发性故障时要多试验、多阅读汽车维修资料、多思考。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p120:e1.  
- **has_symptom**: 2008年款广州本田雅阁2.0L轿车，左前门主控开关装置无法操控左后门玻璃的升降，但左后门自己的玻璃升降开关可以独立控制。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p120:e1.  
- **has_step**: 第1步：先把左后门玻璃升降器机械部位的故障排除掉。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p120:e1.  
- **has_step**: 第2-3步：经过仔细检测，把故障锁定在车门多路控制装置内部集成电路板的相关器件上；随后拆下车门多路控制装置，并打开其内部的集成电路板。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p120:e1.  
- **root_cause**: 故障点：对电路板上与左后门玻璃升降器驱动电动机继电器相关的晶体管进行检测，发现其中一只贴片功率晶体管已经烧坏。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p120:e1.  
- **has_fix**: 第5步：换用良好的多路控制装置后故障消失，操作主控开关上的左后门玻璃升降开关试车，玻璃升降自如，故障彻底排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p120:e1.  
- **has_symptom**: 2007年款广州本田雅阁2.4L轿车，用手动方式能够控制驾驶人侧电动车窗升降，但不具备自动升降模式。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p120:e1.  
- **has_step**: 第1步：先确认故障现象——手动能控制驾驶人侧电动车窗升降，说明该电动车窗电动机本身正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p120:e1.  
- **has_finding**: 第2步：用HDS读取车身电气故障码，显示DTC B1126，含义为驾驶人侧电动车窗电动机B脉冲错误。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p120:e1.  
- **has_step**: 第3步：在HDS上打开测试模式菜单，读取数据列表P/W PLSA（B1126），该项信息显示为EXIT，据此判断电动车窗主控开关存在故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p121:e1.  
- **root_cause**: 故障点为电动车窗主控开关（数据列表P/W PLSA（B1126）显示EXIT所指向）。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p121:e1.  
- **has_fix**: 第4步：更换电动车窗主控开关之后，故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p121:e1.  
- **captioned_as**: 书中图3-58的图题为“检测安全带搭扣开关”，左侧座椅安全带搭扣开关线路故障案例第3步断开3P插头测试时引用；reader无图像输入，图形内容未目检。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p116:e2.  
- **captioned_as**: 书中图3-59的图题为“检测安全带搭扣开关线路”，同一案例第4步检测3号端子与车身搭铁线路时引用；reader无图像输入，图形内容未目检。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p117:e2.  
- **captioned_as**: 书中图3-60的图题为“右前碰撞传感器”，SRS故障指示灯点亮案例第3步检查该传感器时引用；reader无图像输入，图形内容未目检。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p117:e3.  
- **captioned_as**: 书中图3-61的图题为“发动机防盗控制单元”，钥匙遥控失效不能起动案例第2步讲解S-NET防盗通信链时引用；reader无图像输入，图形内容未目检。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p118:e2.  
- **captioned_as**: 书中图3-62的图题为“检查驾驶人侧仪表板下熔断器/继电器盒5号和6号端子”，通信总线故障案例第5步测插接器P（20针）两端子时引用；reader无图像输入，图形内容未目检。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p119:e2.  
- **captioned_as**: 书中图3-63的图题为“本田智能钥匙系统指示灯不亮诊断流程”，第十节（一）故障排除方法第1条引用该流程图；reader无图像输入，流程图内容未目检。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p121:e2.  
- **has_part**: 发动机防盗锁止钥匙注册按三种情形分别给出流程，第一种情形是更换所有的钥匙。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p123:e1.  
- **has_part**: 发动机防盗锁止钥匙注册的第二种情形是所有钥匙丢失时的重新注册。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p123:e1.  
- **has_part**: 发动机防盗锁止钥匙注册的第三种情形是发动机防盗锁止无钥匙控制单元本身的注册。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p123:e1.  
- **has_note**: 书中注意事项：发动机防盗锁止无钥匙控制单元最多可以存储6个发动机防盗锁止钥匙。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p123:e1.  
- **has_step**: 第1步：备好至少一把原始钥匙、其余所有待注册的钥匙，以及发动机防盗锁止ECM/PCM代码。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p123:e1.  
- **has_step**: 第2步：把HDS连接到数据传输插头上。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p123:e1.  
- **has_step**: 第3步：把点火开关转到ON（Ⅱ）位置。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p123:e1.  
- **has_step**: 第4步：在HDS的SYSTEM SELECTION（系统选项）菜单里选择进入IMMOBILIZER（发动机防盗锁止）项。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p123:e1.  
- **has_step**: 第5步：进入IMMOBILIZER（发动机防盗锁止）菜单，先点选KEYS（钥匙）项，接着再点REWRITE KEYS（重写钥匙）项。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p123:e1.  
- **has_step**: 第6步：在KEYS（钥匙）菜单中选择REWRITE KEYS（重写钥匙）执行重写。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p123:e1.  
- **has_step**: 第7步：按照HDS界面上给出的指示完成注册操作。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p123:e1.  
- **has_step**: 第8步：检查发动机是否能用所有已注册的钥匙起动。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p123:e1.  
- **has_step**: 第1步：备好所有的新钥匙，并且已经取得发动机防盗锁止ECM/PCM代码。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p123:e1.  
- **has_step**: 第2步：把HDS连接到数据传输插头上。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p123:e1.  
- **has_step**: 第3步：把点火开关转到ON（Ⅱ）位置。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p123:e1.  
- **has_step**: 第4步：在HDS的SYSTEM SELECTION（系统选项）菜单里选择进入IMMOBILIZER（发动机防盗锁止）项。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p123:e1.  
- **has_step**: 第5步：进入IMMOBILIZER（发动机防盗锁止）菜单，先点选KEYS（钥匙）项，接着再点REWRITE KEYS（重写钥匙）项。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p123:e1.  
- **has_step**: 第6步：在KEYS（钥匙）菜单中选择ALL KEYS LOST（所有钥匙丢失）项。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p123:e1.  
- **has_step**: 第7步：按照HDS界面上给出的指示完成注册操作。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p123:e1.  
- **has_step**: 第8步：检查发动机是否能用所有已注册的钥匙起动。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p123:e1.  
- **has_step**: 第1步：用发动机防盗锁止钥匙（内置钥匙）把点火开关转到ON（Ⅱ）位置。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p123:e1.  
- **has_step**: 第2步：把HDS连接到数据传输插头上。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p123:e1.  
- **has_step**: 第3步：在HDS的SYSTEM SELECT（系统选项）菜单里选择进入IMMOBILIZER（发动机防盗锁止）项。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p123:e1.  
- **has_step**: 第4步：先在MODE（模式）菜单里点IMMOBILIZER SETUP（即发动机防盗锁止设置）项，接着在IMMOBILIZER（发动机防盗锁止）菜单里点REPLACE IMM UNIT（更换IMM单元）项。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p123:e1.  
- **has_step**: 第5步：按照HDS屏幕上给出的指示完成注册操作。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p123:e1.  
- **has_step**: 第6步：检查是否能用注册好的发动机防盗锁止无钥匙控制单元起动发动机。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p123:e1.  
- **has_symptom**: 一辆2008年款广州本田雅阁2.0L轿车行李箱灯不亮；检查见灯泡灯丝已经熔断，更换灯泡后一切正常，但把灯座安装回去之后，行李箱灯再次熄灭。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p123:e1.  
- **has_step**: 第1步：先检查行李箱灯泡，确认灯泡良好无损坏；测量插头的电源端子，发现电压为0V；同时还发现车内顶灯、阅读灯、化妆镜灯都无法点亮，这些灯泡经检查也都良好。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p124:e1.  
- **has_step**: 第2步：查看电路图得知，上述几个用电器统一由发动机舱盖下熔断器/继电器盒内的16号熔丝供电。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p124:e1.  
- **has_step**: 第3步：检查16号熔丝发现已经熔断，更换新熔丝后故障排除；考虑熔丝熔断应是电路短路所致，但检查线束与灯座均良好、未发现短路；进一步观察发现问题出在灯座结构上——灯座上连接灯泡正负极的裸露金属片卡在行李箱顶部安装孔内，安装过程中金属片不慎与车体发生接触，从而造成短路、熔丝熔断。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p124:e1.  
- **root_cause**: 故障点在行李箱灯灯座：灯座上连接灯泡正负极的裸露金属片在安装时与车体发生接触，导致短路、16号熔丝熔断。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p124:e1.  
- **has_fix**: 第4步：更换新的熔丝，并把行李箱灯小心安装回灯座，故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p124:e1.  
- **has_note**: 维修小结：本案例技术难度不大，但反映出维修中易犯的两类错误——其一，操作不规范或不细致会造出新的故障，且新故障有时被误归结为之前的故障，使诊断思路发生偏差；其二，发现一个故障点之后就不再深挖，往往只找到表面原因，没有考虑更深层的原因，最终找不到根本问题。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p124:e1.  
- **has_symptom**: 一辆2008年款广州本田雅阁2.0L轿车，行驶里程3500km，仪表上所有故障灯点亮。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p124:e1.  
- **has_step**: 第1步：先连接HDS诊断，发现HDS无法与车辆通信；不能通信应首先排查F-CAN故障——可能是F-CAN总线出现断路，也可能是车身多路控制单元内部故障造成F-CAN短路或电压异常。于是先拔掉ABS控制单元插头，此时仪表内故障指示灯发生变化，除ABS灯外其余全部熄灭，据此初步判断是ABS控制单元内部故障导致F-CAN问题，从而使HDS无法与车辆连接。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p124:e1.  
- **has_step**: 第2步：更换ABS总泵后再连接HDS，发现仍然无法与车辆连接，此时HIM指示灯的显示如图3-66所示；由于HIM本身没有问题，由此判断可能是DLC某些端子电压异常导致HIM显示异常，需要对各端子电压进行排查。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p124:e1.  
- **has_step**: 第3步：在诊断插头处测得K线电压12V，比正常值偏高；据此推测要么K线某处搭上了电源，要么是与K线相连的某个单元内部出了故障，把K线电位抬到了电源电压。随后对照维修手册，对所有与K线相连的系统逐一排查；当拔下CD主机插头时，HDS指示灯显示恢复正常，并且可以同车辆连接。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p124:e1.  
- **has_step**: 第4步：拆开CD机插头检查，见其中两条相邻导线搭接在一起：一条为K（A3）线，另一条为CD的ACC（A14）线；K线因此被长期抬在12V，HIM显示随之异常，HDS也进不了车辆系统。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p124:e1.  
- **root_cause**: 故障点在CD主机插头处加装的转换插头：该车在外加装导航，导航主机与CD主机之间有一个加装的转换插头，其内部端子比较软，加装人员安装插头时没有装正，使K（A3）线与CD的ACC（A14）线相搭短路，K线因此长期带上ACC电压。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p124:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p125:e1.  
- **has_fix**: 第5步：处理CD插头处K线（A3）与ACC线（A14）之间的短路，故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p124:e1.  
- **has_note**: 维修小结②：ABS控制单元之所以损坏，有可能是K线长时间带上ACC电压所致，但也不排除别的原因。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p125:e1.  
- **has_note**: 维修小结③：F-CAN正常是保证HDS与车辆正常通信的前提——若K线对搭铁短路，HDS依然可以进入车辆系统，只是不能与和K线相连的系统（如车身电气、防起动系统）通信；但若K线对电源短路，那么不管F-CAN好还是坏，HIM指示灯上都会呈现HDS与车辆连不上的状态。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p125:e1.  
- **has_symptom**: 一辆2008年款广州本田雅阁3.5L轿车，驻车制动灯、ABS灯、VSA灯点亮，HDS无法进入车辆系统。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p125:e1.  
- **has_step**: 第1步：该车HDS无法进入，更换HIM以及HDS之后仍然无法进入；HDS或HIM是借助车辆的一些通信线与车上的电脑进行通信的——对CP3车型而言，HDS同PCM之间的通信走的是F-CAN通信线，而HDS同ABS、SRS、车身电气、防起动单元之间的通信走的是K线，参见图3-67。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p125:e1.  
- **has_step**: 第2步：书中列出此车型HDS无法进入的三类原因及检查方法——一是F-CAN短路或者断路，检查方法是测量F-CAN电压；二是K线短路、通过网关导致HDS无法与车辆通信，检查方法是测量K线电压；三是DLC上的SCS线被反向供电（即车上某电脑无主搭铁），检查方法是测量SCS线电压。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p126:e1.  
- **has_value**: 排查HDS无法进入故障时，F-CAN电压的正常值为2.5V。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p126:e1.  
- **has_value**: 排查HDS无法进入故障时，K线电压的正常值为系统电压。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p126:e1.  
- **has_value**: SCS线未对搭铁短接时电压为5V；要是DLC上的SCS线被反向供电——也就是车上某个电脑缺少主搭铁——SCS线电压便会高过5V。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p126:e1.  
- **has_step**: 第3步：按上述方法实测——F-CAN电压2.4V，此车F-CAN无短路现象；K线电压11.5V，K线正常；SCS线电压为8V，说明有某个电脑的主搭铁出现问题；先从简单的入手拔下ABS线束，HDS可以进入车辆系统，因此确定该车故障原因为无ABS主搭铁。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p126:e1.  
- **root_cause**: 故障点为无ABS主搭铁：SCS线电压被反向抬升到8V，拔下ABS线束后HDS即可进入车辆系统，据此确认。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p126:e1.  
- **has_fix**: 第4步：重新处理ABS线束后，故障彻底排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p126:e1.  
- **has_note**: 维修小结：借助SCS线来排查车辆故障的案例通常很复杂，故障点不好定位，所以必须吃透F-CAN系统的原理。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p126:e1.  
- **has_symptom**: 一辆2008年款广州本田雅阁3.5L轿车，点火开关转到ON（Ⅱ）位置时，近光灯和小灯常亮。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p126:e1.  
- **has_step**: 第1步：首先确认故障现象——点火开关转至ON（Ⅱ）位置时近光灯自动常亮，此时小灯也自动常亮。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p126:e1.  
- **has_step**: 第2步：点火开关转到ON（Ⅱ）位置后的2s之内，仪表上小灯、远光灯、转向灯三个指示灯都没点亮，属于异常；接着做仪表自诊断，屏幕显示ERROR2——书中注明该代码表示B-CAN与仪表之间的通信线路存在故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p126:e1.  
- **has_finding**: 第2步仪表自诊断显示ERROR2，书中注明其含义是B-CAN与仪表之间的通信线路存在故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p126:e1.  
- **has_step**: 第3步：接上HDS确认具体故障码——车身电气系统、防起动系统、SRS系统这三个系统都能与HDS正常通信；读取车身电气系统的故障码，DTC为U1280，即通信总线故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p126:e1.  
- **has_finding**: 第3步用HDS读取车身电气系统的故障码，DTC为U1280，含义是通信总线故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p126:e1.  
- **has_step**: 第4步：全面确认故障现象时还发现该车另有若干异常：左前门的车窗玻璃升降不起作用（其余车门升降正常）；刮水器喷不出水；遥控功能也失效，遥控钥匙锁不了车。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p126:e1.  
- **has_step**: 第5步：综合上述故障现象和维修经验，先初步判定为B-CAN通信故障；再对照该车多路集成控制系统的结构图分析，故障应出在与B-CAN通信的线路、相关控制器或其线路之中，可能的故障位置在图3-68上以标注点示出。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p126:e1.  
- **has_step**: 第6步：把钥匙开关转到0档，先断开乘客侧MICU，用HDS清掉故障码后再查故障码是否还在；随后用同样的手法逐个断开其余单元——先断仪表控制单元，再断空调控制单元，然后依次是防起动单元、前照灯调平控制单元、雨水传感器，最后是车门多路控制单元；每断一个就清码重读一次，看故障码会不会再冒出来。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p126:e1.  
- **has_step**: 第7步：当断开车门多路控制单元插接器时，故障码不再出现，初步判断为车门多路控制单元故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p126:e1.  
- **has_step**: 第8步：把车门多路控制单元断开，给它做输入测试，结果其电源与搭铁都正常；至此可判定故障原因是车门多路控制单元内部出了问题。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p126:e1.  
- **has_step**: 第9步：为进一步确认，按图3-69测量车门多路控制单元33号端子与35号端子（这两个端子就是B-CAN通信线）之间的导通情况，结果二者导通；由此确定故障是车门多路控制单元内部故障，造成B-CAN的两根通信线短路。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p127:e1.  
- **root_cause**: 故障点为车门多路控制单元内部故障：其33号端子与35号端子（B-CAN的两根通信线）之间导通，造成B-CAN两根通信线短路。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p126:e1, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p127:e1.  
- **captioned_as**: 书中图3-64的图题为「发动机防盗锁止指示灯不点亮诊断流程」，第十节（一）故障排除方法第2条引用该流程图（上一章c03cases11已登记正文引用指引，图题与图体位于本页）；reader无图像输入，流程图内容未目检。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p122:e1.  
- **captioned_as**: 书中图3-65的图题为「发动机防盗锁止钥匙不能起动发动机诊断流程」，第十节（一）故障排除方法第3条引用该流程图（上一章c03cases11已登记正文引用指引，图题与图体位于本页）；reader无图像输入，流程图内容未目检。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p122:e2.  
- **captioned_as**: 书中图3-66的图题为「HIM指示灯」，K线与ACC线短路案例第2步描述HIM指示灯显示状态时引用；reader无图像输入，图形内容未目检。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p124:e2.  
- **captioned_as**: 书中图3-67的图题为「F-CAN系统」，HDS无法进入案例第1步讲解CP3车型HDS与PCM间F-CAN、与其余单元间K线的通信关系时引用；reader无图像输入，图形内容未目检。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p125:e2.  
- **captioned_as**: 书中图3-68的图题为「B-CAN系统」，B-CAN短路案例第5步标注可能故障位置时引用；reader无图像输入，图形内容未目检。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p127:e2.  
- **captioned_as**: 书中图3-69的图题为「测量车门多路控制单元端子」，B-CAN短路案例第9步测量33号与35号端子导通性时引用；reader无图像输入，图形内容未目检。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p127:e3.  
- **has_step**: 案例4第10步：更换车门多路控制单元；换件并安装到位后，对电动车窗控制单元做重新设定，原先的故障现象全部消失。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p128:e1.  
- **has_step**: 案例4第11步：用HDS复查没有故障码，仪表自诊断同样显示无故障码，故障已排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p128:e1.  
- **has_fix**: 案例4的排除方法：更换车门多路控制单元并重新设定电动车窗控制单元；事后用HDS与仪表自诊断复查均无故障码，故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p128:e1.  
- **has_note**: 案例4维修小结①：处理车身电气故障前，应先把故障现象全面确认清楚再动手拆件检测；善用相关系统的自诊断功能和HDS读取故障码，是缩小故障范围的好办法；没做全面检查、没缩小范围就盲目拆卸车辆部件，容易损坏车上的电子元器件。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p128:e1.  
- **has_note**: 案例4维修小结②：处理B-CAN通信故障时，先要对多路控制系统的整体结构心中有数；把相关控制单元逐个隔离是处置该类故障的好办法，能很快缩小故障范围。若发现某个与B-CAN相关的控制单元有问题，就对该单元做输入测试，测试结果正常便可判定故障在该控制单元本身；若逐个隔离检查下来各单元都正常，则进一步检查通信线路自身的导通性，以及是否与电源或搭铁短路。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p128:e1.  
- **has_note**: 案例4维修小结③：这类故障也可以不用HDS，改用万用表来逐个排除相关控制单元的故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p128:e1.  
- **has_symptom**: 2008年款广州本田雅阁2.4L轿车：左前门电动车窗主控开关只能控制左前门车窗，对其他门窗失去控制，各车门对应的电动车窗开关也不能控制本门车窗。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p128:e2.  
- **has_step**: 第1步：用HDS读取车身控制系统，未发现故障码。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p128:e2.  
- **has_step**: 第2步：根据左前门工作正常、其他门无法工作的故障现象，判断故障一般出在主控开关与电动车窗继电器之间。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p128:e2.  
- **has_step**: 第3步：换上一个良好的继电器再检查，故障依旧。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p128:e2.  
- **has_step**: 第4步：用万用表测仪表板下熔断器/继电器盒内电动车窗继电器的控制电压，12V属正常状态；再测电动车窗继电器与主控开关连接处的3号端子，电压为4V，而标准值应为1.75V，据此说明电动车窗车门多路控制器有故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p128:e2.  
- **has_finding**: 第4步测得3号端子电压4V、偏离1.75V的标准值，书中据此判定电动车窗车门多路控制器故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p128:e2.  
- **has_fix**: 第5步：更换车门多路控制装置，故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p128:e2.  
- **has_note**: 维修小结：电控车门的主控开关把车门多路控制集成在一起，排查此类故障时必须借助电路图来分析排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p128:e2.  
- **has_value**: 本案例中电动车窗继电器的控制电压以12V为正常状态。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p128:e2.  
- **has_value**: 本案例中电动车窗继电器与主控开关连接处3号端子的标准电压为1.75V（该车实测4V，偏离标准）。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p128:e2.  
- **has_symptom**: 2007年款广州本田雅阁2.4L轿车，已行驶11万km：车辆能起动，但仪表无显示。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p128:e3.  
- **has_step**: 第1步：根据故障现象分析，可能的原因有三类——一是仪表内部故障，二是驾驶人侧熔断器盒内部故障，三是熔丝熔断等。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p128:e3.  
- **has_step**: 第2步：先检查驾驶人侧仪表板下的熔断器/继电器盒，发现21号熔丝已经熔断；换上新熔丝后起动车辆，一挂入R位熔丝又熔断，说明线路中存在短路故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p128:e3.  
- **has_step**: 第3步：查维修手册，21号熔丝涉及的电路包括：倒车灯、仪表控制模块、组合开关控制装置、导航装置、车门多路控制装置、多路集成控制装置（MICU）、前排乘客侧电动车窗开关指示灯、换档锁止电磁阀（A/T）等；其中包含倒车灯线路，而该车加装了倒车雷达并从倒车灯取电，一挂倒档就烧熔丝，说明故障与倒车线路短路有关。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p129:e1.  
- **has_finding**: 故障与倒车线路短路有关：该车加装的倒车雷达从倒车灯接电源，一挂倒档21号熔丝就熔断。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p129:e1.  
- **root_cause**: 故障点：加装的倒车雷达电源线连接处绝缘胶布脱落，形成短路，挂R位时烧断21号熔丝，导致仪表无显示。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p129:e1.  
- **has_fix**: 第4步：检查倒车雷达的电源线路，发现接倒车雷达的电源线连接处绝缘胶布已经脱落；用胶布重新包扎并换上新熔丝后，仪表显示恢复正常，挂倒档也不再烧熔丝，故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p129:e1.  
- **has_symptom**: 2008年款广州本田雅阁2.0L轿车，行驶5000km后车主反映：左前门玻璃能升降，但「AUTO」功能无法正常运行。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p129:e2.  
- **has_step**: 第1步：先确认左前玻璃升降机、熔丝和线路完好；找到左前电动车窗控制线路图，分别测量车门多路控制与车窗电动机之间3号与5号、22号与6号、20号与3号端子的线路，均无短路或断路；车窗电动机2号端子与车身搭铁也正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p129:e2.  
- **has_step**: 第2步：用试灯测车窗电动机5号端子，试灯点亮；测电动车窗6号端子，玻璃升降时试灯不亮；测电动机3号端子，玻璃升降时试灯只是微亮——说明缺少脉冲A信号。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p129:e2.  
- **has_finding**: 第2步试灯检测表明缺少脉冲A信号：电动机5号端子试灯点亮，6号端子升降时不亮，3号端子升降时仅微亮。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p129:e2.  
- **has_step**: 第3步：用HDS检测，左前玻璃升降过程中驾驶人侧电动车窗的脉冲A数值显示「无」，而正常应显示「检测」，据此判定左前车窗电动机内部的脉冲发生器故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p129:e2.  
- **root_cause**: 故障点：左前车窗电动机内部的脉冲发生器故障，玻璃升降时无脉冲A信号输出，导致「AUTO」功能失效。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p129:e2.  
- **has_fix**: 第4步：更换左前车窗电动机后，故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p129:e2.  
- **has_section**: 第四章「新款奥德赛车系维修案例」下设第一节「发动机系统故障诊断实例」（本范围page:130起进入第四章）。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p130:e1.  
- **has_section**: 第一节下设小节「一、发动机起动困难故障的诊断排除与实例」，本范围含该小节3个案例。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p130:e1.  
- **has_section**: 第一节下设小节「二、发动机不能起动故障的诊断排除与实例」，本范围含该小节2个案例。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p131:e5.  
- **has_section**: 第一节下设小节「三、发动机怠速不良故障的诊断排除与实例」，本范围含该小节第1个案例（热车怠速不稳），小节后续内容超出page:133。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p133:e4.  
- **has_symptom**: 2008年款广州本田奥德赛轿车，配K24A6发动机：发动机熄火之后就再也无法起动。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p130:e2.  
- **has_step**: 第1步：检查仪表上的故障指示灯（MIL），正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p130:e2.  
- **has_step**: 第2步：用HDS读取发动机故障码，没有任何显示。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p130:e2.  
- **has_step**: 第3步：用万用表测得蓄电池电压12.8V，说明蓄电池正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p130:e2.  
- **has_step**: 第4步：接上燃油压力表测得油压250kPa，明显偏低（一般约为350kPa），说明燃油系统有故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p130:e2.  
- **has_step**: 第5步：拆下燃油泵，看到燃油泵滤网严重堵塞，正是它造成燃油压力过低。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p130:e2.  
- **has_fix**: 第6步：换上新的燃油泵滤网和过滤器后，发动机正常起动，故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p130:e2.  
- **root_cause**: 故障点：燃油泵滤网严重堵塞，燃油压力过低，导致发动机熄火后无法起动。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p130:e2.  
- **has_value**: 本案例实测蓄电池电压12.8V，书中判定为正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p130:e2.  
- **has_value**: 本案例实测燃油压力250kPa，书中判定为明显偏低。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p130:e2.  
- **has_value**: 书中给出的燃油压力一般水平约为350kPa。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p130:e2.  
- **has_symptom**: 2008年款广州本田奥德赛2.4L轿车，配K24A6发动机，行驶8.9万km：冷车起动困难，热车后怠速和加速工况都正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p130:e3.  
- **has_step**: 第1步：读取发动机故障码，没有任何故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p130:e3.  
- **has_step**: 第2步：检查发现点火火花偏弱，更换4个点火线圈后再起动发动机，故障依旧。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p130:e3.  
- **has_step**: 第3步：查燃油压力——打开点火开关时压力表指示360kPa；关闭点火开关约15min后，保持压力（燃油保持压力）约230kPa，说明油压正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p130:e3.  
- **has_step**: 第4步：拆下喷油器清洗后起动发动机重新检查，故障没有好转。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p130:e3.  
- **has_step**: 第5步：冷车难起动而热车正常，怀疑与发动机冷却液温度传感器有关；拆下发动机ECT传感器（即ECT传感器1），用加热法测试，发现其电阻变化与标准不符。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p130:e3.  
- **has_fix**: 第6步：更换ECT传感器1后，故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p130:e3.  
- **root_cause**: 故障点：ECT传感器1的电阻变化偏离标准，向ECM/PCM提供错误信号，导致发动机冷车起动困难。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p130:e3, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p131:e1.  
- **has_note**: 维修小结：冷却液温度传感器阻值变化出错，使ECM/PCM拿到错误的信号，从而引起发动机冷车起动困难。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p130:e3, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p131:e1.  
- **has_value**: 本案例打开点火开关时燃油压力表指示360kPa。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p130:e3.  
- **has_value**: 本案例关闭点火开关约15min后的燃油保持压力约为230kPa，书中判定油压正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p130:e3.  
- **has_symptom**: 2009年款广州本田奥德赛2.4L轿车，行驶12万km：发动机起动困难，且起动后容易熄火。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p131:e2.  
- **has_step**: 第1步：先用HDS读取故障码，没有任何故障码显示。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p131:e2.  
- **has_step**: 第2步：仔细检查发动机的电子控制系统，未发现任何异常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p131:e2.  
- **has_step**: 第3步：点火线圈检查正常；拆下火花塞见间隙为1.1mm，但所有火花塞都呈灰白色，说明可燃混合气过稀；随后对燃油系统做免拆清洗，清洗后故障依旧。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p131:e2.  
- **has_step**: 第4步：测试燃油压力，发现发动机熄火瞬间油压偏低，说明燃油泵压力调节器可能存在故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p131:e2.  
- **has_step**: 第5步：按图4-1所示，从燃油箱上拆下燃油泵总成。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p131:e2.  
- **has_step**: 第6步：按图4-2所示，更换燃油泵压力调节器，再按相反顺序把燃油泵总成安装好。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p131:e2.  
- **has_fix**: 第7步：起动发动机，发动机正常起动，故障现象消除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p131:e2.  
- **root_cause**: 故障点：燃油泵压力调节器故障（发动机熄火瞬间燃油压力偏低），导致起动困难且起动后易熄火。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p131:e2.  
- **captioned_as**: 书中图4-1的图题为「拆下燃油泵总成」，燃油泵压力调节器故障案例第5步从燃油箱拆燃油泵总成时引用；reader无图像输入，图形内容未目检。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p131:e3.  
- **captioned_as**: 书中图4-2的图题为「更换燃油泵压力调节器」，燃油泵压力调节器故障案例第6步更换调节器时引用；reader无图像输入，图形内容未目检。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p131:e4.  
- **has_symptom**: 2008年款广州本田奥德赛：发动机无法起动，仪表上故障指示灯点亮，防起动指示灯不亮。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p131:e5.  
- **has_step**: 第1步：把点火开关置于ON（Ⅱ）位，在燃油加注口处听不到燃油泵运转的声音（正常情况下能听到燃油泵泵油声），说明燃油控制线路有故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p131:e5.  
- **has_step**: 第2步：连接HDS故障诊断仪读取发动机故障码，没有任何故障码显示。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p131:e5.  
- **has_step**: 第3步（燃油泵控制原理，线路见图4-3）：PGM-FI继电器由两个单独的继电器组成——点火开关置于ON（Ⅱ）位置时，ECM/PCM通过E9端子接电源，进而控制E7端子搭铁，PGM-FI主继电器1（FIMAIN）的工作端因此通电，把蓄电池电压输出到PGM-FI主继电器2（FUELPUMP）的控制端；与此同时ECM/PCM控制主继电器2的E17端子搭铁2s，主继电器2吸合，给燃油泵提供2s工作电流，使燃油系统增压；发动机起动或运转期间，E17端子一直保持搭铁。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p131:e5, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p132:e1.  
- **has_step**: 第4步：测试PGM-FI主继电器2，工作正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p132:e2.  
- **has_step**: 第5步：按图4-4，点火开关置于ON（Ⅱ）位置时，测PGM-FI主继电器2的4P插接器3号端子与车身搭铁之间的电压，为12V，正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p132:e2.  
- **has_step**: 第6步：按图4-5，测PGM-FI主继电器2的4P插接器1号端子与车身搭铁之间的电压，为12V，正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p132:e2.  
- **has_step**: 第7步：重新安装PGM-FI主继电器2。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p132:e2.  
- **has_step**: 第8步：按图4-6，点火开关ON（Ⅱ）位置时检查车身搭铁与ECM/PCM插接器E17端子之间的导通性——不导通（正常应导通2s）；直接给E17端子搭铁，发动机能正常起动；说明ECM/PCM不能控制E17端子搭铁，防起动灯不亮，属ECM/PCM故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p132:e2.  
- **has_finding**: 第8步测得E17端子与车身搭铁之间不导通（正常应导通2s），而直接给E17端子搭铁发动机即可起动，判定ECM/PCM存在故障；防起动灯不亮也指向ECM/PCM。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p132:e2.  
- **root_cause**: 故障点：ECM/PCM故障，无法按控制逻辑让E17端子搭铁，PGM-FI主继电器2不吸合、燃油泵得不到工作电流，导致发动机无法起动、防起动指示灯不亮。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p132:e2.  
- **has_fix**: 第9步：更换ECM/PCM并进行匹配，发动机能正常起动，故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p132:e2.  
- **has_note**: 维修小结：把ECM/PCM的燃油控制线路搞清楚，对维修起关键作用。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p133:e1.  
- **captioned_as**: 书中图4-3的图题为「燃油泵控制线路图」，燃油泵电路故障案例第3步讲解PGM-FI继电器控制原理时引用；reader无图像输入，图形内容未目检。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p132:e3.  
- **captioned_as**: 书中图4-4的图题为「PGM-FI主继电器2的4P插接器（一）」，燃油泵电路故障案例第5步测3号端子电压时引用；reader无图像输入，图形内容未目检。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p132:e4.  
- **captioned_as**: 书中图4-5的图题为「PGM-FI主继电器2的4P插接器（二）」，燃油泵电路故障案例第6步测1号端子电压时引用；reader无图像输入，图形内容未目检。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p132:e5.  
- **captioned_as**: 书中图4-6的图题为「检测ECM/PCM插接器E17端子」，燃油泵电路故障案例第8步检查E17端子导通性时引用，图体印在page:133；reader无图像输入，图形内容未目检。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p133:e2.  
- **has_symptom**: 2008年款广州本田奥德赛2.4L轿车：有时能顺利起动，有时起动困难，还偶尔出现冷却液温度偏高的现象。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p133:e3.  
- **has_step**: 第1步：针对起动困难，先用万用表测蓄电池，电压为14.5V，属正常状态。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p133:e3.  
- **has_step**: 第2步：检查发电机的发电量——加速到2500r/min时，万用表显示电压在13.5~14.3V之间变化，处于规定技术范围内，说明发电机工作正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p133:e3.  
- **has_step**: 第3步：用HDS读取发动机故障码，没有任何显示。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p133:e3.  
- **has_step**: 第4步：检查发动机冷却系统——冷却液面正常，冷却液温度高时风扇能正常工作，且冷却水泵与节温器在一星期前的10万km保养中已经更换，说明冷却系统没有故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p133:e3.  
- **has_step**: 第5步：按维修经验，冷却液温度高多半是发动机冷却液温度传感器失灵所致，于是更换该传感器后起动发动机路试，故障依旧。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p133:e3.  
- **has_step**: 第6步：经全面仔细检查，发现发动机缸体上的曲轴位置传感器安装螺栓有松动迹象；拆下后看到传感器的螺栓孔已经裂开。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p133:e3.  
- **has_fix**: 第7步：重新更换曲轴位置传感器后起动发动机，恢复正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p133:e3.  
- **root_cause**: 故障点：曲轴位置传感器本体并未损坏，但其安装螺栓孔裂开（安装位置出现裂痕），导致有时检测不到发动机信号，造成发动机有时无法起动的故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p133:e3.  
- **has_note**: 维修小结：该传感器本身没有损坏，只是安装位置出现裂痕，引起有时无法检测到发动机信号而造成故障；检修或安装零件时要按规定的力矩拧紧，用力过大将会损坏元件。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p133:e3.  
- **has_value**: 本案例实测蓄电池电压14.5V，书中判定为正常状态。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p133:e3.  
- **has_value**: 本案例加速到2500r/min时发电电压在13.5~14.3V之间变化，书中判定在规定技术范围内。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p133:e3.  
- **has_symptom**: 2009年款广州本田奥德赛2.4L轿车：维修过发动机之后出现热车怠速不稳，而冷车和加速工况均正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p133:e4.  
- **has_step**: 第1步：先用HDS读取发动机故障码，没有任何故障码（DTC）。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p133:e4.  
- **has_step**: 第2步：检查发动机冷却液温度传感器和节气门体，以及发动机电脑控制系统，结果均正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p133:e4.  
- **has_step**: 第3步：测得气缸压力1216kPa，处在正常的技术范围内。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p133:e4.  
- **has_step**: 第4步：询问车主得知该车曾因冷却液温度过高造成拉缸而大修；按维修经验怀疑气门调整不当，拆下发动机盖罩检查，进气门与排气门的间隙都是0.21mm（标准值：进气门0.21~0.25mm、排气门0.25~0.29mm），比正常值偏小。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p133:e4.  
- **has_fix**: 第5步：按照标准重新调整进气门和排气门后，发动机工作正常，故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p133:e4.  
- **root_cause**: 故障点：气门调整不当——进气门与排气门间隙均只有0.21mm，小于标准值，使发动机充气量不足；热车时气门热态膨胀、间隙变得更小，导致热车怠速不稳。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p133:e4.  
- **has_note**: 维修小结：该车因气门调整不当使发动机充气量不足，影响了发动机功率；热车时气门在热态下膨胀、间隙变得更小，更容易造成发动机转速不稳。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p133:e4.  
- **has_value**: 本案例实测气缸压力1216kPa，书中判定在正常技术范围内。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p133:e4.  
- **has_value**: 本案例实测进气门与排气门间隙均为0.21mm，比正常值偏小。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p133:e4.  
- **has_value**: 书中给出的气门间隙标准值：进气门0.21~0.25mm，排气门0.25~0.29mm。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p133:e4.  
- **has_section**: 本范围page:134起续小节「三、发动机怠速不良故障的诊断排除与实例」，含该小节第2个案例（怠速不稳开空调易熄火）与第3个案例（怠速转速居高不下）。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p134:e2.  
- **has_section**: 本范围含小节「四、发动机自动熄火故障的诊断排除与实例」共5个案例：发动机容易熄火、冷车容易熄火、燃油滤网堵塞、气门间隙过小、点火正时不对。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p135:e3.  
- **has_section**: 本范围含小节「五、燃油喷射系统故障的诊断排除与实例」共2个案例：发动机加速不良、发动机加速不畅。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p137:e2.  
- **has_section**: 本范围含小节「六、发动机其他故障原因与排除」共5个案例：冷却系统故障、燃油表指示不准、水泵故障、原地着车故障灯点亮、发动机故障灯亮；其中第5个案例内容跨出本范围。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p137:e5.  
- **has_symptom**: 2009年款广州本田奥德赛2.4L轿车，行驶5.7万km，车主反映发动机怠速不稳、一开空调就容易熄火。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p134:e1.  
- **has_step**: 第1步：先用HDS读取发动机故障码，无任何故障码显示。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p134:e1.  
- **has_step**: 第2步：起动发动机保持怠速，用听筒逐个检查喷油器，每个都有咔哒声，据此判定喷油器工作正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p134:e1.  
- **has_step**: 第3步：关闭点火开关并断开喷油器插头，测得各喷油器1号与2号端子之间的电阻均为10~13Ω；拆下喷油器用超声波清洗机清洗后装复试车，怠速恢复稳定，但怠速开空调时发动机仍容易熄火。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p134:e1.  
- **has_value**: 本案例各喷油器1号与2号端子之间实测电阻均为10~13Ω，书中据此判定喷油器电阻正常并转入清洗。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p134:e1.  
- **has_step**: 第4步：分析开空调时发动机负荷增大、怠速应当提高，怠速提不上去就容易自动熄火；检查怠速控制系统线路均正常；拆下节气门体未见明显过脏或损坏；为确认故障，用良好的节气门体替换试验，开空调时发动机不再自动熄火，判定原节气门体有故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p134:e1.  
- **has_fix**: 排除方法（第5步）：更换节气门体并完成匹配后，发动机一切恢复正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p134:e1.  
- **root_cause**: 故障点：原节气门体故障——开空调负荷增大时怠速无法提高，导致发动机容易自动熄火（替换良好节气门体后故障消失而确认）。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p134:e1.  
- **has_symptom**: 2013年款广州本田奥德赛2.4L轿车，发动机怠速转速居高不下，甚至达到1100r/min（书中给出的正常怠速为750r/min左右）。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p134:e2.  
- **has_value**: 本案例怠速甚至达到1100r/min，书中给出的正常怠速为750r/min左右。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p134:e2.  
- **has_step**: 第1-2步：先用HDS读取发动机故障码，无故障码显示；根据维修经验判断应是节气门过脏所致，需要对节气门进行清洗。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p134:e2.  
- **has_step**: 第3步：将进气系统强力清洗保护剂安装到免拆清洗仪中（书中图4-7）。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p134:e2.  
- **has_step**: 第4步：把清洗管伸到节气门的旁边（书中图4-8）。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p134:e2.  
- **has_step**: 第5步：把排气管连接在排气管路中（书中图4-9），起动发动机进行清洗。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p134:e2.  
- **has_step**: 第6步：重新用HDS对节气门进行怠速学习（书中图4-10）。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p134:e2.  
- **has_step**: 第7步：怠速学习完成后关闭点火开关，再起动发动机重新检查，怠速恢复正常，故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p135:e1.  
- **has_fix**: 排除方法：以免拆清洗仪清洗节气门（清洗保护剂+清洗管伸至节气门旁+排气管接入管路），再用HDS完成节气门怠速学习，怠速恢复正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p134:e2, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p135:e1.  
- **root_cause**: 故障点：节气门过脏，导致发动机怠速转速居高不下（清洗并怠速学习后恢复正常）。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p134:e2, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p135:e1.  
- **captioned_as**: 书中图4-7的图题为「安装免拆清洗仪」，怠速转速居高不下案例第3步安装清洗保护剂时引用；reader无图像输入，图形内容未目检。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p134:e3.  
- **captioned_as**: 书中图4-8的图题为「清洗管放置」，怠速转速居高不下案例第4步把清洗管伸到节气门旁边时引用；reader无图像输入，图形内容未目检。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p134:e3.  
- **captioned_as**: 书中图4-9的图题为「将排气管连接在排气管路中」，怠速转速居高不下案例第5步连接排气管时引用，图体印在page:135；reader无图像输入，图形内容未目检。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p135:e2.  
- **captioned_as**: 书中图4-10的图题为「节气门怠速学习」，怠速转速居高不下案例第6步用HDS做怠速学习时引用，图体印在page:135；reader无图像输入，图形内容未目检。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p135:e2.  
- **has_symptom**: 2009年款广州本田奥德赛（K24Z2发动机）轿车：在行驶中突然熄火，但起动多次后又能着车。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p135:e4.  
- **has_step**: 第1步：接车后试车，连续起动多次能着车且发动机运转正常；长时间试车也未再出现突然熄火，故障指示灯也没有异常亮起。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p135:e4.  
- **has_step**: 第2步：用HDS读取故障码，发动机电控系统显示一切正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p135:e4.  
- **has_step**: 第3步：分别检查凸轮轴位置传感器、曲轴位置传感器和点火线圈的线路，结果都正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p135:e4.  
- **has_step**: 第4步：分析该故障出现后又能自行好转，且ECM/PCM中没有故障码存储，说明发动机电脑没有问题；转而怀疑点火系统故障、特别是点火线圈性能不稳定造成突发性故障，但更换点火线圈后故障依旧。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p135:e4.  
- **has_step**: 第5步：测量凸轮轴位置传感器与曲轴位置传感器等3个传感器的电阻，数值均在标准范围内。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p135:e4.  
- **has_step**: 第6步：检查燃油压力，发现燃油压力过低。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p135:e4.  
- **has_fix**: 排除方法：更换燃油压力调节器后，发动机故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p135:e4.  
- **root_cause**: 故障点：燃油压力过低，书中通过更换燃油压力调节器使故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p135:e4.  
- **has_symptom**: 2008年款广州本田奥德赛（K24A6发动机）轿车：冷车起动困难、容易熄火，热车后发动机工作正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p135:e5.  
- **has_step**: 第1步：用HDS读取发动机故障码，显示正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p135:e5.  
- **has_step**: 第2步：起动发动机读取数据流，冷却液温度传感器的读数变化正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p135:e5.  
- **has_step**: 第3步：拆下火花塞检查，间隙1.1mm属正常范围，但颜色呈灰白色，说明可燃混合气过稀。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p135:e5.  
- **has_value**: 本案例火花塞间隙实测1.1mm，书中判定在正常范围；火花塞颜色灰白被解读为混合气过稀。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p135:e5.  
- **has_step**: 第4步：喷油器和燃油压力检查均无异常；检查真空软管、进气软管时发现进气软管进气处有502胶水粘过的迹象，拆下后确认软管已经爆裂。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p135:e5.  
- **has_fix**: 排除方法（第5步）：更换进气软管后起动发动机，故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p135:e5.  
- **root_cause**: 故障点：进气软管爆裂（曾用502胶水粘补）导致漏气，可燃混合气过稀，造成冷车起动困难、容易熄火。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p135:e5.  
- **has_note**: 维修小结：维修电控发动机时不能完全依赖检测工具，常规检测方法对排除故障也能起到至关重要的作用。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p136:e1.  
- **has_symptom**: 2009年款广州本田奥德赛2.4L轿车，行驶4.6万km后，出现发动机在紧急制动时容易熄火的故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p136:e2.  
- **has_step**: 第1-2步：先用HDS读取故障码，没有任何显示；再仔细检查发动机和自动变速器的电子控制系统，均未发现异常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p136:e2.  
- **has_step**: 第3步：点火线圈检查正常；拆检火花塞，间隙1.1mm，且各火花塞颜色全部呈灰白，显示可燃混合气过稀。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p136:e2.  
- **has_fix**: 排除方法（第4步）：清洗喷油器和燃油箱，并更换燃油泵滤网后，故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p136:e2.  
- **root_cause**: 故障点：燃油滤网堵塞（加入劣质汽油所致），发动机紧急制动时容易加油不畅，从而导致熄火。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p136:e2.  
- **has_note**: 维修小结：该车加油时加入了劣质汽油，使燃油滤网堵塞；紧急制动时容易供油不畅，引起发动机熄火。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p136:e2.  
- **has_symptom**: 2009年款广州本田奥德赛2.4L轿车，装备K24Z2发动机，行驶8.7万km；急加速时发动机容易熄火，即使偶尔不熄火也加速不良；怠速时一开空调发动机就熄火，热车较长时间后怠速仍明显偏低。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p136:e3.  
- **has_step**: 第1步：用自诊断系统读取故障码，没有任何显示。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p136:e3.  
- **has_step**: 第2步：根据故障现象初步判断为喷油器积炭堵塞，清洗后故障依旧存在。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p136:e3.  
- **has_step**: 第3步：拆下节气门体清洗并重新匹配后，故障有所好转，但冷车开空调时发动机仍然马上熄火。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p136:e3.  
- **has_step**: 第4步：检查空调系统，包括制冷剂压力及电磁离合器，均无故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p136:e3.  
- **has_step**: 第5步：拆下发动机盖罩仔细检查，发现进、排气门间隙只有0.15mm；按标准参数（进气门0.21~0.25mm、排气门0.25~0.29mm）重新调整气门后，故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p136:e3.  
- **has_value**: 本案例实测进、排气门间隙均只有0.15mm，小于标准值。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p136:e3.  
- **has_value**: 书中给出的气门间隙标准参数：进气门0.21~0.25mm，排气门0.25~0.29mm。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p136:e3.  
- **root_cause**: 故障点：气门间隙过小（实测0.15mm），使发动机充气效率变低、功率变小，导致发动机容易熄火。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p136:e3.  
- **has_note**: 维修小结：气门间隙过小使发动机充气效率下降、功率输出变小，因此发动机容易熄火。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p136:e3.  
- **has_symptom**: 2009年款广州本田奥德赛（K24Z2发动机）轿车，行驶8.2万km，平时经常跑高速；在途中突然熄火，熄火后再也无法起动。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p136:e4.  
- **has_step**: 第1步：先查发动机点火系统，电压一切正常，没有损坏迹象。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p136:e4.  
- **has_step**: 第2步：检查燃油系统，油泵工作正常、压力也正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p136:e4.  
- **has_step**: 第3步：测得气缸压力850kPa，而书中给出的标准为1180kPa以上，压力明显偏低。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p136:e4.  
- **has_value**: 本案例实测气缸压力为850kPa，明显偏低。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p136:e4.  
- **has_value**: 书中给出的气缸压力标准为1180kPa以上。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p136:e4.  
- **has_step**: 第4步：拆下发动机正时链条检查，发现链条已经跳齿（原文作「调齿」）；进一步拆下气缸盖检查，发现气门全部有不同程度的损坏。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p136:e4.  
- **has_fix**: 排除方法（第5步）：更换全部进、排气门，并重新调整点火正时和气门间隙后，发动机工作正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p136:e4.  
- **root_cause**: 故障点：正时链条跳齿（原文作「调齿」）导致点火正时不对，并连带气门全部不同程度损坏。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p136:e4.  
- **root_cause**: 故障点：气门全部有不同程度损坏，气缸压力仅850kPa，导致熄火后无法再起动。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p136:e4.  
- **has_note**: 维修小结：该车熄火后车主一直设法起动发动机，最终造成气门损坏；车辆无法起动时应先查明原因再起动，不能一直强行起动，否则会引起不良后果。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p136:e4, book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p137:e1.  
- **has_symptom**: 2008年款广州本田奥德赛（K24A6发动机）轿车，行驶4.5万km后，发动机出现发抖并伴随加速不良的故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p137:e3.  
- **has_step**: 第1步：用HDS读取发动机故障码，无任何故障码显示。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p137:e3.  
- **has_step**: 第2步：拆下进气软管检查，发现节气门体内部严重积炭。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p137:e3.  
- **has_step**: 第3步：拆下火花塞，发现其中两个气缸的火花塞附有胶状物质，书中说明这是汽油品质不好引起的。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p137:e3.  
- **has_step**: 第4步：询问车主得知，该车一直在同一加油站加油，最近一次改在其他加油站加油之后才出现上述故障，据此断定是汽油品质不好引起的发动机故障，建议车主清洗油路和电路。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p137:e3.  
- **has_step**: 第5-6步：拆下节气门体和喷油器；用化油器清洗剂清洗节气门体，喷油器放到超声波清洗机上清洗；清洗完装复后，再用免拆清洗机清洗油路。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p137:e3.  
- **has_fix**: 排除方法（第7步）：用HDS匹配发动机怠速后起动车辆，怠速稳定且加速正常，故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p137:e3.  
- **root_cause**: 故障点：汽油品质不良（换加油站加油后出现故障），燃烧不完全造成节气门体积炭与火花塞附着胶状物，导致发动机发抖、加速不良。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p137:e3.  
- **has_note**: 维修小结：建议车主使用品质良好的汽油；电控发动机对汽油质量要求较高，质量不过关的燃油会造成燃烧不完全、引起积炭，最终导致发动机工作不正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p137:e3.  
- **has_symptom**: 2009年款广州本田奥德赛2.4L轿车，行驶7.8万km后，加速时发动机出现发抖现象。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p137:e4.  
- **has_step**: 第1步：先检查燃油压力，打开点火开关时燃油压力指示为350kPa，在正常压力范围内。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p137:e4.  
- **has_value**: 本案例打开点火开关时燃油压力指示350kPa，书中判定在正常范围内。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p137:e4.  
- **has_step**: 第2步：起动发动机，用点火正时灯检查点火正时，未发现任何可疑情况。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p137:e4.  
- **has_step**: 第3步：拆下爆燃传感器做功能测试，发现该传感器反应不灵敏；重新更换后试车，故障依旧。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p137:e4.  
- **has_step**: 第4步：拆下点火线圈，发现内部有较多白色氧化物；清理干净后试车，加速状况明显好转；书中据此认定故障源于点火线圈工作性能不稳定。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p137:e4.  
- **has_fix**: 排除方法（第5步）：拆检火花塞发现间隙过小；更换4个点火线圈和4个火花塞后试车，发动机动力性明显增强，故障彻底排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p137:e4.  
- **root_cause**: 故障点：点火线圈工作性能不稳定（内部有较多白色氧化物），并伴火花塞间隙过小，导致加速时发动机发抖。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p137:e4.  
- **has_symptom**: 2009年款广州本田奥德赛（K24Z2发动机）轿车，行驶里程约9万km；最近行驶中发动机冷却液温度过高甚至开锅；因驾驶人疏忽，在高温情况下仍继续行驶，最终车辆熄火且无法继续行驶。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p137:e6.  
- **has_step**: 第1步：检查发现发动机后部暖风水管破裂，大量冷却液流失，引起冷却液温度过高；同时又发现散热器上水管有老化漏水现象。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p138:e1.  
- **has_step**: 第2步：更换水管时，在拔下水管的同时发现冷却液里流出淡黄色油水混合物。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p138:e1.  
- **has_step**: 第3步：拆下气缸盖，对冷却系水管、缸体与缸盖的水套以及暖风散热器内的油水混合物进行清理；更换破裂的2根水管，并把其余老化的暖风水管一并更换；装好气缸垫和气缸盖后将发动机装复。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p138:e1.  
- **has_step**: 第4步：起动发动机运转良好；经路试冷却液温度正常，故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p138:e1.  
- **has_step**: 第5步：行驶500多km后，发动机冷却液温度再次过高。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p138:e1.  
- **has_step**: 第6步：用HDS读取发动机冷却液温度在98~100℃，温度确实偏高。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p138:e1.  
- **has_value**: 本案例HDS读取的冷却液温度为98~100℃，书中判定确实偏高。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p138:e1.  
- **has_step**: 第7步：查找该车冷却风扇控制线路图，对风扇控制线路进行检测，结果正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p138:e1.  
- **has_step**: 第8步：风扇高低速运转正常，可排除因风扇控制系统电路导致冷却液温度过高的可能。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p138:e1.  
- **has_step**: 第9步：加足散热器冷却液，接上HDS故障诊断仪进行爬坡路试。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p138:e1.  
- **has_step**: 第10步：爬坡过程中HDS监测的冷却液温度基本在正常范围内，风扇高低速运转信号显示明确；爬到坡顶打开发动机舱盖后，发现快怠速热敏阀座有慢性渗水迹象。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p138:e1.  
- **has_step**: 第11步：认真检查后确定快怠速热敏阀及相关小水管出现泄漏；拆下该阀及水管时发现冷却液里仍有油水混合物，说明散热器本身过脏、冷却性能下降。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p138:e1.  
- **has_fix**: 排除方法（第12步）：向散热器加注清洗液清洗几次后，重新安装快怠速热敏阀及相关小水管，再加注防冻液并排净冷却系中的空气；路试冷却液温度恢复正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p138:e1.  
- **root_cause**: 故障点之一：发动机后部暖风水管破裂（另有散热器上水管老化漏水），大量冷却液流失，是首次冷却液温度过高的原因。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p138:e1.  
- **root_cause**: 故障点之二：快怠速热敏阀及相关小水管泄漏（阀座慢性渗水），是修复后行驶500多km温度再次过高的原因。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p138:e1.  
- **root_cause**: 故障点之三：散热器本身过脏、冷却性能下降（冷却液中持续出现油水混合物）。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p138:e1.  
- **has_symptom**: 2008年款广州本田奥德赛（K24A6发动机）轿车；客户来店反映汽油加满后，燃油表指针只能指示到中间位置。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p138:e2.  
- **has_step**: 第1步：经仪表自诊断等检查，发现汽油表浮子的滑片电阻触点处有明显锈渍；人工把燃油表发送装置抬到顶（要持续1min左右指针才会到位），油表指针仍不能指到顶——滑片电阻出现异常接触电阻，使总电阻增大。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p138:e2.  
- **has_step**: 第2步：更换新的浮子滑片电阻后，燃油表能正常指示到油表的4/5位置，遂交车；客户使用三天后反映汽油用掉半箱时油表指针突然到底、燃油指示灯点亮；书中分析指针突然到底很可能是燃油表传感器电路突然断路；因发送装置是前几天刚换的，先检查发送装置和仪表线路，结果完好无断路。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p138:e2.  
- **has_step**: 第3步：最后仔细检查发现，滑片电阻处附着有不明黑色物质，因此检测电阻时显示无穷大。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p138:e2.  
- **has_fix**: 排除方法（第4步）：更换汽油发送装置后，故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p138:e2.  
- **root_cause**: 故障点：燃油表浮子滑片电阻触点先有锈渍、后又有不明黑色物质附着，接触电阻异常（甚至无穷大），导致燃油表指示失准。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p138:e2.  
- **has_note**: 维修小结：更换新零件后一定要进行全面测试，以免造成返修、引起客户不满。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p138:e2.  
- **has_symptom**: 2008年款广州本田奥德赛2.4L轿车，配置K24A6发动机，行驶3.8万km后发动机出现过热现象，之后伴随加速无力。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p139:e1.  
- **has_step**: 第1步：检查冷却系统管路没有泄漏，冷却液液位也在规定的上下限之间。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p139:e1.  
- **has_step**: 第2步：用HDS读取发动机故障码，显示一切正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p139:e1.  
- **has_step**: 第3步：发动机过热时冷却风扇并未处于高速状态，说明风扇控制系统或冷却系统已发生故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p139:e1.  
- **has_step**: 第4步：用HDS读取冷却液温度传感器1，温度高于96.5℃，而温度传感器2为85℃，两个传感器读数相差较大，判定为冷却循环系统故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p139:e1.  
- **has_value**: 本案例HDS读取：冷却液温度传感器1高于96.5℃，温度传感器2为85℃，两读数相差较大。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p139:e1.  
- **has_step**: 第5步：拧松水泵带轮装配螺栓并拆下水泵带轮，逆时针转动水泵时发现转动不灵活，说明水泵内部有故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p139:e1.  
- **has_step**: 第6步：排出发动机冷却液后拆下水泵，发现内部已出现锈蚀。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p139:e1.  
- **has_step**: 第7步：更换水泵的同时将节温器一并更换，然后添加本田专用防冻液并进行排空操作。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p139:e1.  
- **has_step**: 第8步：起动发动机待达到正常温度后读取两传感器数据流，相差为2℃，说明冷却液循环正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p139:e1.  
- **has_value**: 修复后正常温度下两温度传感器数据流相差2℃，书中据此判定冷却液循环正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p139:e1.  
- **has_step**: 第9步：当温度达到105℃时，冷却风扇高速运转，过热故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p139:e1.  
- **has_value**: 本案例修复后冷却风扇高速运转对应的温度为105℃。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p139:e1.  
- **root_cause**: 故障点：水泵内部锈蚀、转动不灵活，冷却液循环不良，导致发动机过热并加速无力。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p139:e1.  
- **has_note**: 维修小结：更换或添加冷却液时一定要使用本田专用冷却液，防止冷却系统内出现过早损坏。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p139:e1.  
- **has_symptom**: 2008年款广州本田奥德赛轿车，发动机故障灯常亮；用专用故障诊断仪清掉故障码后，故障灯又会点亮。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p139:e2.  
- **has_step**: 第1步：HDS读取故障码为P2118（节气门作动器性能故障）；此时发动机最高转速3000r/min；故障码能清掉，但起动发动机到1500r/min时故障灯又亮起。书中分析可能原因有：传感器本身故障、线路故障（包括短路及断路）、发动机电脑故障；但依次检查及更换这些部件后故障依然如故。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p139:e2.  
- **has_value**: 本案例故障时发动机最高转速为3000r/min；起动发动机到1500r/min时故障灯再次点亮。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p139:e2.  
- **has_finding**: 本案例HDS读取的故障码为P2118，书中释义为节气门作动器性能故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p139:e2.  
- **has_step**: 第2步：仔细检查发现，只要车上用电设备一工作故障灯就会亮起，因此怀疑发电机故障；拔下发电机插头再试车，故障果然不再出现。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p139:e2.  
- **has_fix**: 排除方法（第3步）：重新插上插头后用万用表检查发电量正常，但故障指示灯又点亮，判断发电机内部可能出现短路；更换发电机后故障彻底排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p139:e2.  
- **root_cause**: 故障点：发电机内部短路——用电设备一工作故障灯即点亮，拔下发电机插头故障消失，换发电机后彻底排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p139:e2.  
- **has_symptom**: 2007年款广州本田奥德赛轿车，行驶9.8万km；添加汽油行驶一段路程后，发动机故障灯亮。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p139:e3.  
- **has_step**: 第1步：用HDS读取故障码为P0141，书中释义为后氧传感器加热器S2加热器故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p139:e3.  
- **has_finding**: 本案例HDS读取的故障码为P0141，书中释义为后氧传感器加热器S2加热器故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p139:e3.  
- **has_step**: 第2步：用HDS读数据流，发现后氧传感器加热器关闭、信号电压为1.43V；检查后氧传感器加热器电路，未发现异常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p139:e3.  
- **has_value**: 本案例数据流中后氧传感器加热器关闭时的信号电压为1.43V。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p139:e3.  
- **has_step**: 案例5第3步（接上一章第1-2步）：怀疑氧传感器本身故障并更换，结果发动机刚起动时一切正常，运转约1分钟后加热器关闭，故障码再次出现。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p140:e1.  
- **has_finding**: 案例5第4步：细看数据流，故障灯点亮的同一时刻后氧加热器电流升到约4.03A、明显偏大；对照电路图，后氧传感器加热器经ECM/PCM内部晶体管搭铁构成回路，初步判定ECM/PCM内部故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p140:e1.  
- **has_fix**: 案例5第5步（收尾）：更换发动机ECM/PCM并重新做匹配，故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p140:e1.  
- **has_note**: 维修小结：正确运用HDS做发动机数据流分析在维修过程中很重要，必须掌握其基础知识才能顺利排除发动机故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p140:e1.  
- **has_symptom**: 案例6现象：2008年款广州本田奥德赛2.4L，点火开关转到ON(II)位置后散热器风扇一直高速运转，冷凝器风扇却不转动，开启空调时冷凝器风扇能正常工作。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p140:e2.  
- **root_cause**: 案例6书中罗列的可能原因（未逐一确认为故障点）：一是风扇控制线路短路或散热器风扇继电器粘连，二是PCM损坏，三是散热器冷却液温度传感器损坏等。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p140:e2.  
- **has_step**: 案例6第1步：对照风扇控制线路图，把ECM/PCM插头E(31P)的第19号端子断开后散热器风扇停转，该端子连接散热风扇高速运转的控制线路，据此断定ECM/PCM之后的风扇控制电路整体正常，疑点集中到ECM/PCM本身与散热器冷却液温度传感器2。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p140:e2.  
- **has_step**: 案例6第2步：用HDS读发动机数据流，ECT传感器1指示73℃、ECT传感器2指示75℃，两者仅相差2℃，说明冷却液温度传感器正常、ECM/PCM对水温信号的采集也正常，怀疑ECM/PCM自身故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p140:e2.  
- **has_fix**: 案例6第3步：更换ECM/PCM并完成匹配，再次打开点火开关时散热器风扇不再运转，故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p140:e2.  
- **root_cause**: 案例6故障点：ECM/PCM内部故障，不能发出准确的风扇控制指令，但采集冷却液温度传感器信号的功能正常；更换并匹配后故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p140:e2.  
- **has_note**: 维修小结提醒：本故障源于ECM/PCM内部损坏，判断时要区分指令输出与信号采集两种功能，维修过程中一定要认真分析。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p140:e2.  
- **has_symptom**: 案例7现象：2009年款广州本田奥德赛轿车，装K24Z2发动机，怠速转速过高，仪表板上的转速表有小幅度摆动。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p140:e3.  
- **has_step**: 案例7第1步：该车怠速偏高，实测转速1100r/min，正常值约700r/min；用HDS读发动机故障码，没有任何显示。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p140:e3.  
- **has_step**: 案例7第2步：关闭点火开关后重新对节气门体做匹配，故障没有变化。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p140:e3.  
- **has_step**: 案例7第3步：HDS读发动机数据流，ECT传感器1显示70℃，而ECT传感器2显示96℃，两个读数差距过大，判定ECT传感器1故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p140:e3.  
- **has_fix**: 案例7第4步：更换发动机ECT传感器1后起动，怠速降到680r/min且运转稳定，故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p140:e3.  
- **root_cause**: 案例7故障点：ECT传感器1失效（读数70℃，与ECT传感器2的96℃明显背离），PCM据误判为冷车状态而维持快怠速，怠速因此偏高；更换后排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p140:e3.  
- **has_note**: 维修小结：冷却液温度传感器出故障后，PCM会按冷车状态处理，发动机停留在快怠速工况，造成怠速过高。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p140:e3.  
- **has_symptom**: 案例8现象：2009年款广州本田奥德赛2.4L，行驶3万km，在车库停放3个月后起动发动机，散热器出现「开锅」现象（诊断步骤在本页未展开，续下页）。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p140:e4.  
- **has_step**: 案例8第1步：检查散热器、水管、水泵等部位未见泄漏，冷却液液面正常，使用的也是本田专用冷却液。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p141:e1.  
- **has_step**: 案例8第2步：起动发动机检查，水泵与节温器工作都正常；运行约10min后仪表即显示冷却液温度偏高，到15min时散热器出现「开锅」。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p141:e1.  
- **has_step**: 案例8第3步：用HDS读取故障码没有任何显示，冷却液温度传感器和散热器风扇经查都在正常工作。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p141:e1.  
- **has_step**: 案例8第4步：读取发动机数据流，没有发现任何异常情况。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p141:e1.  
- **has_step**: 案例8第5步：检查排气管，发现管尾排出的气流偏小，据此判断排气管堵塞。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p141:e1.  
- **has_fix**: 案例8第6步：拆下排气管发现内部积炭较多，把积炭彻底清理干净后装复，故障彻底排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p141:e1.  
- **root_cause**: 案例8故障点：排气管内积炭过多造成堵塞，进而引发发动机冷却液温度过高；车辆在车库长时间停放（3个月）是诱因，清理积炭后故障即消除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p141:e1.  
- **has_note**: 维修小结：该车因在车库停放3个月而出现排气管堵塞，引起水温过高，把堵塞物清理干净就能排除故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p141:e1.  
- **has_symptom**: 案例9现象：2009年款广州本田奥德赛2.4L，发动机怠速不稳，加速时排气管冒黑烟；当转速升到1000r/min时加速又恢复正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p141:e2.  
- **has_step**: 案例9第1步：先检查发动机燃油系统，未见泄漏，燃油压力也没有偏低。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p141:e2.  
- **has_step**: 案例9第2步：利用HDS检查发动机电子控制系统，没有发现任何故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p141:e2.  
- **has_step**: 案例9第3步：拆下火花塞测量气缸压力，读数1250kPa，高于气缸标准压力的最小值1180kPa，说明气缸压力正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p141:e2.  
- **has_step**: 案例9第4步：检查空气供给系统，没有发现泄漏。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p141:e2.  
- **has_step**: 案例9第5步：拆下气缸盖细查，发现第3缸的两个进气门已经变形、转动不灵活并产生漏气；更换两个新气门，再用气门座铰刀修整缸盖上的气门座，装复起动后故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p141:e2.  
- **root_cause**: 案例9故障点：第3缸两个进气门变形漏气。怠速时进入气缸的空气量少，漏气使发动机运转不平顺；无负荷时气门运动速度低、漏气时间更长，怠速不稳因此更突出。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p141:e2.  
- **has_note**: 维修小结：发动机怠速运转时缸内空气量少，气门漏气最容易造成运转不稳，这一机理在本案例中得到印证。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p141:e2.  
- **has_symptom**: 案例10现象：2008年款广州本田奥德赛2.4L，装K24A6发动机，行驶11万km，发动机经过大修后出现内部异响。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p141:e3.  
- **has_step**: 案例10第1步：起动发动机用听诊仪检查，异响来自发动机缸体下部，怀疑内部安装不当，于是决定把缸体重新装配一遍。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p141:e3.  
- **has_step**: 案例10第2步：分解检查发现止推垫圈上有磨损痕迹，曲轴轴颈和对应的轴承盖等其他部位都没有可疑之处。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p141:e3.  
- **has_fix**: 案例10第3步：更换止推垫圈，按规定力矩拧紧轴承盖螺栓，发动机装复起动后异响消除，故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p141:e3.  
- **root_cause**: 案例10故障点：维修人员未按技术标准装好止推垫圈，运转中垫圈磨损并产生异响；更换垫圈并按标准力矩紧固后排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p141:e3.  
- **has_note**: 维修小结：本例异响的根源是止推垫圈未按规定装好，提醒发动机维修作业一定要严格按技术标准执行。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p141:e3.  
- **has_section**: 本范围page:142起进入第二节「自动变速器故障诊断实例」，下设「一、自动变速器故障排除方法」（诊断流程见图4-11）与「二、故障实例」两部分；本范围抽取实例1~7。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p142:e1.  
- **captioned_as**: 书中图4-11的图题为「自动变速器故障诊断流程」，印在「一、自动变速器故障排除方法」正文之下，图体为一张流程框图。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p142:e3.  
- **has_finding**: 图4-11流程图内容：先做自动变速器基本检查共六项（ATF液位、ATF技术状况、油液泄漏、换档拉索、各控制开关、发动机怠速转速），异常时视情修理或更换；正常则诊断发动机、判别电子系统与机械故障，再做手动换档试验——不正常走HDS读码并检修更换零件的支路，正常走失速、时滞、油压三项试验的支路；修理完成后道路试验确认，必要时更换自动变速器总成。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p142:e3.  
- **has_symptom**: 实例1现象：2009年款广州本田奥德赛轿车，配5档自动变速器，行驶4.3万km，长途行驶过程中自动变速器出现频繁换档。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p142:e2.  
- **has_step**: 实例1第1步：接车检查自动变速器油，液位低于下限刻度，补加到规定位置后试车；车速升至90km/h时频繁换档现象重现，且冲击比较明显。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p142:e2.  
- **has_step**: 实例1第2步：先用HDS读取自动变速器故障码，显示为DTC P0713，含义是ATF温度传感器电路断路。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p143:e1.  
- **has_finding**: 实例1中HDS读取的故障码为P0713，书中给出的释义是ATF温度传感器电路断路故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p143:e1.  
- **has_step**: 实例1第3步：按故障指示检查ATF温度传感器电路，断开换档电磁阀盖上的换档电磁阀线束插头，点火开关转到ON(II)，用万用表测得插头6号端子与车身搭铁之间电压为5V，说明ATF温度传感器供电正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p143:e1.  
- **captioned_as**: 书中图4-12的图题为「换档电磁阀线束插头」，实例1第3步测6号端子供电电压时引用。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p143:e2.  
- **has_finding**: 图4-12图体：换档电磁阀线束插头为8端子式，端子两行排布（上行1/2/3、下行5/6/7/8），6号端子的导线标记为TATF（红/黄），图中电压表一端接6号端子、另一端接地。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p143:e2.  
- **has_step**: 实例1第4步：如图4-13所示，测换档电磁阀线束插头6号端子与7号端子之间电压，读数5V左右，说明ATF温度传感器与PCM之间的连接线路没有故障，问题只在传感器本身或其线束插头。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p143:e1.  
- **captioned_as**: 书中图4-13的图题为「测量ATF温度传感器与PCM电路」，实例1第4步测6-7号端子间电压时引用。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p143:e3.  
- **has_finding**: 图4-13图体：同一8端子插头上，电压表跨接在6号端子（TATF，红/黄线）与7号端子（SG2，绿/黑线）之间。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p143:e3.  
- **has_step**: 实例1第5步：测量换档电磁阀线束插头6号端子与7号端子之间的ATF温度传感器电阻，结果为无穷大，说明通往传感器的线路或传感器本身已损坏。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p143:e1.  
- **has_step**: 实例1第6步：ATF温度传感器与电磁阀线束连成一体（换档电磁阀线束），装在变速器壳体内部；拆下换档电磁阀罩后，看到与ATF温度传感器相连的导线已经断开。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p143:e1.  
- **has_fix**: 实例1第7步：更换之后测量6号端子与7号端子间电阻为18kΩ，处于标准技术范围内，装复试车，故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p143:e1.  
- **root_cause**: 实例1故障点：与ATF温度传感器相连的导线断开（该传感器与电磁阀线束一体化布置在变速器壳体内）；更换后端子间电阻恢复到18kΩ的正常范围。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p143:e1.  
- **has_symptom**: 实例2现象：2009年款广州本田奥德赛轿车，行驶4.5万km后在高速路上出现车速达到120km/h后再加速也无法提高的故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p143:e4.  
- **has_step**: 实例2第1步：检查发现自动变速器油过脏，更换后试车，故障没有变化。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p143:e4.  
- **has_step**: 实例2第2步：做失速试验，D位和R位的失速转速都是1850r/min，对照标准值2100r/min偏低。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p143:e4.  
- **root_cause**: 实例2第3步（书中罗列的候选原因，非最终确认）：一是发动机输出功率不足，二是液力变矩器离合器活塞故障，三是换档锁止阀故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p143:e4.  
- **has_step**: 实例2第4步：检查发动机没有发现异常，用HDS读取发动机动态数据流，各项指标都正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p143:e4.  
- **has_step**: 实例2第5步：使用HDS做测试，换档锁止阀工作正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p143:e4.  
- **has_step**: 实例2第6步：拆下液力变矩器检查单向离合器——正常应逆时针锁止、顺时针自由转动，实测两个方向都能转动，单向性已经丧失；变矩器为整体式部件一般不维修，征得车主同意后整体更换。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p143:e4.  
- **has_finding**: 实例2检验结果：液力变矩器内的单向离合器两个方向都能转动，不再具有单向锁止功能，据此判定单向离合器损坏。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p143:e4.  
- **has_fix**: 实例2第7步：更换液力变矩器并重新加注ATF，在高速路试车半小时未再出现无法提速，一个月后跟踪回访仍正常，故障彻底排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p144:e1.  
- **has_note**: 维修小结：经常跑长途且自动变速器长期高负荷工作、加上出车前检查不到位，容易造成变速器早期损坏；行车前一定要检查油、水、电。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p144:e1.  
- **root_cause**: 实例2故障点：液力变矩器内部单向离合器损坏、丧失单向锁止功能（失速转速1850r/min低于标准2100r/min与之对应）；因变矩器为整体式不维修，整体更换后高速无法提速的故障彻底排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p144:e1.  
- **has_symptom**: 实例3现象：2009年款广州本田奥德赛2.4L，行驶时自动变速器始终处在3档，无法进行换档。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p144:e2.  
- **has_step**: 实例3第1步：用HDS读取故障码，显示DTC P0718，含义是输入轴（主轴）速度传感器间歇性故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p144:e2.  
- **has_finding**: 实例3中HDS读取的故障码为P0718，书中给出的释义是输入轴（主轴）速度传感器间歇性故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p144:e2.  
- **has_step**: 实例3第2步：断开输入轴速度传感器插头，点火开关转到ON(II)，如图4-14所示用万用表测插头1号端子与车身搭铁间电压为5V，供电正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p144:e2.  
- **captioned_as**: 书中图4-14的图题为「检测传感器供电线路」，实例3第2步测1号端子供电时引用。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p144:e3.  
- **has_finding**: 图4-14图体：输入轴速度传感器插头为3端子式（1/2/3一字排开），图中标注VCC2（黄/蓝）导线，电压表一端接插头端子、另一端搭铁；正文本步测的是1号端子。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p144:e3.  
- **has_step**: 实例3第3步：如图4-15所示，测量输入轴速度传感器插头2号端子与车身搭铁之间电压为5V，说明与PCM连接的信号线路正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p144:e2.  
- **captioned_as**: 书中图4-15的图题为「检测传感器信号线路」，实例3第3步测2号端子信号时引用。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p144:e4.  
- **has_finding**: 图4-15图体：同一3端子插头上标注NM（白/红）导线，电压表一端接插头端子、另一端搭铁；正文本步测的是2号端子。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p144:e4.  
- **has_step**: 实例3第4步：测量输入轴（主轴）速度传感器插头2号端子与3号端子之间的电压为5V，说明传感器的搭铁线路正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p144:e2.  
- **has_fix**: 实例3第5步：更换输入轴速度传感器，清除故障码后故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p144:e2.  
- **root_cause**: 实例3故障点：输入轴速度传感器故障使输入PCM的控制信号异常，PCM对自动变速器发出的控制指令随之失误，档位因此锁定在3档；更换传感器后排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p144:e2.  
- **has_symptom**: 实例4现象：2009年款广州本田奥德赛轿车，行驶5.5万km后加速时，自动变速器换档瞬间出现冲击感。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p144:e5.  
- **has_step**: 实例4第1步：用HDS读取故障码，显示DTC P0963，含义是自动变速器离合器压力控制电磁阀A故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p144:e5.  
- **has_finding**: 实例4中HDS读取的故障码为P0963，书中给出的释义是自动变速器离合器压力控制电磁阀A故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p144:e5.  
- **has_step**: 实例4第2步：断开自动变速器离合器压力控制电磁阀A插头，如图4-16所示用万用表测插头1号端子与2号端子之间的电阻为8Ω，标准值为3~10Ω，处于正常范围。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p144:e5.  
- **captioned_as**: 书中图4-16的图题为「检测自动变速器离合器压力控制电磁阀A电阻」（图题分三行排在页面右下），实例4第2步测线圈电阻时引用。  
  Source kind: `BOOK_FIGURE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p144:e6.  
- **has_step**: 实例4第3步：点火开关转到ON(II)位置，测量电磁阀A插头1号端子与2号端子之间的电压为蓄电池电压，说明供电线路正常。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p144:e5.  
- **has_step**: 实例4第4步：用一根跨接线把蓄电池负极接到换档电磁阀A插头2号端子，另一根把正极接到1号端子，通电时听到间歇性的「咔哒」声，据此判断电磁阀有卡滞。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p145:e1.  
- **has_step**: 实例4第5步：拆下自动变速器离合器压力控制电磁阀A，看到电磁阀油道内有油污，说明阀因卡滞而动作缓慢。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p145:e1.  
- **has_fix**: 实例4第6步：把电磁阀体的油道和变速器壳体清洁干净，更换电磁阀A后试车，故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p145:e1.  
- **root_cause**: 实例4故障点：离合器压力控制电磁阀A的油道存有油污、阀体卡滞动作缓慢——线圈电阻8Ω虽在标准3~10Ω内，但通电试验出现间歇「咔哒」声；清洁油道并更换电磁阀后排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p145:e1.  
- **has_symptom**: 实例5现象：2009年款广州本田奥德赛2.4L，行驶中车速在70km/h左右时车辆异常抖动，加速后抖动立即消失。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p145:e2.  
- **has_step**: 实例5第1步：先检查底盘及悬架，没有发现碰撞或人为损坏的痕迹。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p145:e2.  
- **has_step**: 实例5第2步：半轴磨损或松旷容易引起行驶抖动，检查发现该车半轴有松旷；用另一台车的半轴替换验证，故障现象没有消除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p145:e2.  
- **has_step**: 实例5第3步：液力变矩器锁止不正常同样会引起车辆抖动；行车记录仪摄取的车辆数据显示，车速在70km/h左右时变矩器锁止功能出现异常，这是抖动的主要原因。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p145:e2.  
- **has_fix**: 实例5第4步：更换液力变矩器，试车后故障消失。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p145:e2.  
- **root_cause**: 实例5故障点：液力变矩器锁止功能在车速70km/h左右出现异常，造成车辆抖动；更换变矩器后抖动消失（半轴松旷经替换验证被排除）。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p145:e2.  
- **has_symptom**: 实例6现象：2009年款广州本田奥德赛轿车，行驶7.8万km后出现自动变速器换档困难。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p145:e3.  
- **has_step**: 实例6第1步：用HDS读取自动变速器故障码，结果正常，无故障码。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p145:e3.  
- **has_step**: 实例6第2步：检查自动变速器油，油色为棕红色，没有发现其他可疑情况。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p145:e3.  
- **has_step**: 实例6第3步：检查变速杆拉索，发现偏松，重新调整后试车，故障没有变化。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p145:e3.  
- **has_fix**: 实例6第4步：拆下自动变速器换档开关，发现其内部触点磨损异常，说明开关已损坏；更换开关并重新调整，故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p145:e3.  
- **root_cause**: 实例6故障点：自动变速器换档开关内部触点磨损异常，引起换档困难；更换开关并重新调整后排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p145:e3.  
- **has_symptom**: 实例7现象：2009年款广州本田奥德赛轿车，配5档自动变速器，加速时出现发动机换档迟钝。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p145:e4.  
- **has_step**: 实例7第1步：用HDS读取故障码，显示P0705，含义是变速器档位开关故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p145:e4.  
- **has_finding**: 实例7中HDS读取的故障码为P0705，书中给出的释义是变速器档位开关故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p145:e4.  
- **has_finding**: 实例7中故障码P0705的含义指向变速器档位开关，但后续检查确认真正损坏的是开关的连接导线，开关本身未见异常描述。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p145:e4.  
- **has_step**: 实例7第2步：清除故障码后重新读取，没有DTC出现，判断为间歇性故障。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p145:e4.  
- **has_step**: 实例7第3步：检查换档开关的连接插头，发现接到插头的黄色/红色导线只剩下两根细铜丝，该导线已经损坏。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p145:e4.  
- **has_fix**: 实例7第4步：把损坏导线重新连接并包扎好，清除故障码后故障排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p145:e4.  
- **root_cause**: 实例7故障点：变速器档位开关连接插头的黄色/红色导线几乎断裂、只剩两根细铜丝，引发加速时换档迟钝；重新连接包扎并清码后排除。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p145:e4.  
- **lists_dtc**: 表 1-2 中故障码 P0301 对应的检测项目是「检测到1号气缸缺火」，MIL 状态为点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p32:e1.  
- **lists_dtc**: 表 1-2 中故障码 P0302 对应的检测项目是「检测到2号气缸缺火」，MIL 状态为点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p32:e1.  
- **lists_dtc**: 表 1-2 中故障码 P0303 对应的检测项目是「检测到3号气缸缺火」，MIL 状态为点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p32:e1.  
- **lists_dtc**: 表 1-2 中故障码 P0304 对应的检测项目是「检测到4号气缸缺火」，MIL 状态为点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p32:e1.  
- **lists_dtc**: 表 1-2 中故障码 P0325 对应的检测项目是「爆燃传感器电路故障」，MIL 状态为点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p32:e1.  
- **lists_dtc**: 表 1-2 中故障码 P0335 对应的检测项目是「曲轴位置（CKP）传感器无信号」，MIL 状态为点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p32:e1.  
- **lists_dtc**: 表 1-2 中故障码 P0339 对应的检测项目是「曲轴位置（CKP）传感器电路间歇性中断」，MIL 状态为点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p32:e1.  
- **lists_dtc**: 表 1-2 中故障码 P0351 对应的检测项目是「1号气缸点火线圈电路故障」，MIL 状态为点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p32:e1.  
- **lists_dtc**: 表 1-2 中故障码 P0352 对应的检测项目是「2号气缸点火线圈电路故障」，MIL 状态为点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p32:e1.  
- **lists_dtc**: 表 1-2 中故障码 P0353 对应的检测项目是「3号气缸点火线圈电路故障」，MIL 状态为点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p32:e1.  
- **lists_dtc**: 表 1-2 中故障码 P0354 对应的检测项目是「4号气缸点火线圈电路故障」，MIL 状态为点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p32:e1.  
- **lists_dtc**: 表 1-2 中故障码 P0365 对应的检测项目是「凸轮轴位置（CMP）传感器无信号」，MIL 状态为点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p32:e1.  
- **lists_dtc**: 表 1-2 中故障码 P0369 对应的检测项目是「凸轮轴位置（CMP）传感器间歇性中断」，MIL 状态为点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p32:e1.  
- **lists_dtc**: 表 1-2 中故障码 P0401 对应的检测项目是「废气再循环（EGR）流量不足」，MIL 状态为点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p32:e1.  
- **lists_dtc**: 表 1-2 中故障码 P0404 对应的检测项目是「废气再循环（EGR）阀电路量程／性能故障」，MIL 状态为点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p32:e1.  
- **lists_dtc**: 表 1-2 中故障码 P0406 对应的检测项目是「废气再循环（EGR）阀位置传感器电路电压高」，MIL 状态为点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p32:e1.  
- **lists_dtc**: 表 1-2 中故障码 P0420 对应的检测项目是「催化剂系统效率低于阈值」，MIL 状态为点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p32:e1.  
- **lists_dtc**: 表 1-2 中故障码 P0443 对应的检测项目是「蒸发排放（EVAP）炭罐净化阀电路故障」，MIL 状态为点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p32:e1.  
- **lists_dtc**: 表 1-2 中故障码 P0522 对应的检测项目是「发动机机油压力（EOP）传感器电路电压低」，MIL 状态为点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p32:e1.  
- **lists_dtc**: 表 1-2 中故障码 P0523 对应的检测项目是「发动机机油压力（EOP）传感器电路电压高」，MIL 状态为点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p32:e1.  
- **lists_dtc**: 表 1-2 中故障码 P0532 对应的检测项目是「空调压力传感器电路电压低」，MIL 状态为点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p32:e1.  
- **lists_dtc**: 表 1-2 中故障码 P0533 对应的检测项目是「空调压力传感器电路电压高」，MIL 状态为点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p32:e1.  
- **lists_dtc**: 表 1-2 中故障码 P0562 对应的检测项目是「充电系统电压低」，MIL 状态为点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p32:e1.  
- **lists_dtc**: 表 1-2 中故障码 P0563 对应的检测项目是「ECM／PCM 电源电路电压异常」，MIL 状态为点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p32:e1.  
- **lists_dtc**: 表 1-2 中故障码 P0602 对应的检测项目是「ECM／PCM 程序错误」，MIL 状态为点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p32:e1.  
- **lists_dtc**: 表 1-2 中故障码 P0606 对应的检测项目是「ECM／PCM 处理器故障」，MIL 状态为点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p32:e1.  
- **lists_dtc**: 表 1-2 中故障码 P060A 对应的检测项目是「PCM（A／T系统）内部控制单元故障」，MIL 状态为点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p32:e1.  
- **lists_dtc**: 表 1-2 中故障码 P062F 对应的检测项目是「ECM／PCM 内部控制单元保持存储器（KAM）故障」，MIL 状态为点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p32:e1.  
- **lists_dtc**: 表 1-2 中故障码 P0630 对应的检测项目是「VIN 未编程或不匹配」，MIL 状态为点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p32:e1.  
- **lists_dtc**: 表 1-2 中故障码 P0685 对应的检测项目是「ECM／PCM 动力控制电路／内部电路故障」，MIL 状态为点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p32:e1.  
- **lists_dtc**: 表 1-2 中故障码 P0720 对应的检测项目是「输出轴（副轴）速度传感器电路故障」，MIL 状态为点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p32:e1.  
- **lists_dtc**: 表 1-2 中故障码 P1077 对应的检测项目是「进气歧管调节（IMT）阀持续处于高转速位置」，MIL 状态为点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p32:e1.  
- **lists_dtc**: 表 1-2 中故障码 P1078 对应的检测项目是「进气歧管调节（IMT）阀持续处于低转速位置」，MIL 状态为点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p32:e1.  
- **lists_dtc**: 表 1-2 中故障码 P1109 对应的检测项目是「大气压力（BARO）传感器电路超出范围过高」，MIL 状态为点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p32:e1.  
- **lists_dtc**: 表 1-2 中故障码 P1157 对应的检测项目是「空燃比（A／F）传感器（S1）电路电压高」，MIL 状态为点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p32:e1.  
- **lists_dtc**: 表 1-2 中故障码 P1297 对应的检测项目是「电气负载检测器（ELD）电路电压低」，MIL 状态为点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p33:e1.  
- **lists_dtc**: 表 1-2 中故障码 P1298 对应的检测项目是「电气负载检测器（ELD）电路电压高」，MIL 状态为点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p33:e1.  
- **lists_dtc**: 表 1-2 中故障码 P1549 对应的检测项目是「充电系统电压高」，MIL 状态为点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p33:e1.  
- **lists_dtc**: 表 1-2 中故障码 P1658 对应的检测项目是「ETCS（电子节气门控制系统）控制继电器接通故障」，MIL 状态为点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p33:e1.  
- **lists_dtc**: 表 1-2 中故障码 P1659 对应的检测项目是「ETCS（电子节气门控制系统）控制继电器断开故障」，MIL 状态为点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p33:e1.  
- **lists_dtc**: 表 1-2 中故障码 P1683 对应的检测项目是「节气门默认位置弹簧性能故障」，MIL 状态为点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p33:e1.  
- **lists_dtc**: 表 1-2 中故障码 P1684 对应的检测项目是「节气门回位弹簧性能故障」，MIL 状态为点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p33:e1.  
- **lists_dtc**: 表 1-2 中故障码 P16BB 对应的检测项目是「交流发电机 B 端子电路电压低」，MIL 状态为点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p33:e1.  
- **lists_dtc**: 表 1-2 中故障码 P16BC 对应的检测项目是「交流发电机 FR 端子电路／IGP 电路电压低」，MIL 状态为点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p33:e1.  
- **lists_dtc**: 表 1-2 中故障码 P2101 对应的检测项目是「电子节气门控制系统（ETCS）故障」，MIL 状态为点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p33:e1.  
- **lists_dtc**: 表 1-2 中故障码 P2118 对应的检测项目是「节气门执行器电流量程／性能故障」，MIL 状态为点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p33:e1.  
- **lists_dtc**: 表 1-2 中故障码 P2122 对应的检测项目是「APP 传感器 A（TP 传感器 D）电路电压低」，MIL 状态为点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p33:e1.  
- **lists_dtc**: 表 1-2 中故障码 P2123 对应的检测项目是「APP 传感器 A（TP 传感器 D）电路电压高」，MIL 状态为点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p33:e1.  
- **lists_dtc**: 表 1-2 中故障码 P2127 对应的检测项目是「APP 传感器 B（TP 传感器 E）电路电压低」，MIL 状态为点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p33:e1.  
- **lists_dtc**: 表 1-2 中故障码 P2128 对应的检测项目是「APP 传感器 B（TP 传感器 E）电路电压高」，MIL 状态为点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p33:e1.  
- **lists_dtc**: 表 1-2 中故障码 P2135 对应的检测项目是「节气门位置（TP）传感器 A／B 相关电压不正常」，MIL 状态为点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p33:e1.  
- **lists_dtc**: 表 1-2 中故障码 P2138 对应的检测项目是「APP 传感器 A／B（TP 传感器 D／E）相关电压不正常」，MIL 状态为点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p33:e1.  
- **lists_dtc**: 表 1-2 中故障码 P2176 对应的检测项目是「节气门执行器控制系统怠速未学习」，MIL 状态为点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p33:e1.  
- **lists_dtc**: 表 1-2 中故障码 P2184 对应的检测项目是「发动机冷却液温度（ECT）传感器 2 电路电压低」，MIL 状态为点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p33:e1.  
- **lists_dtc**: 表 1-2 中故障码 P2185 对应的检测项目是「发动机冷却液温度（ECT）传感器 2 电路电压高」，MIL 状态为点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p33:e1.  
- **lists_dtc**: 表 1-2 中故障码 P2228 对应的检测项目是「大气压力（BARO）传感器电路电压低」，MIL 状态为点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p33:e1.  
- **lists_dtc**: 表 1-2 中故障码 P2229 对应的检测项目是「大气压力（BARO）传感器电路电压高」，MIL 状态为点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p33:e1.  
- **lists_dtc**: 表 1-2 中故障码 P2238 对应的检测项目是「空燃比（A／F）传感器（S1）AFS＋电路低电压」，MIL 状态为点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p33:e1.  
- **lists_dtc**: 表 1-2 中故障码 P2252 对应的检测项目是「空燃比（A／F）传感器（S1）AFS－电路低电压」，MIL 状态为点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p33:e1.  
- **lists_dtc**: 表 1-2 中故障码 P2271 对应的检测项目是「副热氧传感器（副 HO2S（S2））电路信号过强」，MIL 状态为点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p33:e1.  
- **lists_dtc**: 表 1-2 中故障码 P2413 对应的检测项目是「废气再循环（EGR）系统量程／性能故障」，MIL 状态为点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p33:e1.  
- **lists_dtc**: 表 1-2 中故障码 P2610 对应的检测项目是「ECM／PCM 点火关闭内部定时器性能故障」，MIL 状态为点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p33:e1.  
- **lists_dtc**: 表 1-2 中故障码 P2646 对应的检测项目是「VTEC 系统保持开启状态，无法开启」，MIL 状态为点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p33:e1.  
- **lists_dtc**: 表 1-2 中故障码 P2647 对应的检测项目是「VTEC 系统保持关闭状态，无法关闭」，MIL 状态为点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p33:e1.  
- **lists_dtc**: 表 1-2 中故障码 P2648 对应的检测项目是「摇臂轴控制阀电路电压低」，MIL 状态为点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p33:e1.  
- **lists_dtc**: 表 1-2 中故障码 P2649 对应的检测项目是「摇臂轴控制阀电路电压高」，MIL 状态为点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p33:e1.  
- **lists_dtc**: 表 1-2 中故障码 P2A00 对应的检测项目是「空燃比（A／F）传感器（S1）电路范围／性能故障」，MIL 状态为点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p33:e1.  
- **lists_dtc**: 表 1-2 中故障码 U0028（或U0029） 对应的检测项目是「F-CAN 故障（ECM／PCM）」，MIL 状态为点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p33:e1.  
- **lists_dtc**: 表 1-2 中故障码 U0121 对应的检测项目是「F-CAN 故障（ECM／PCM－ABS 调制器控制单元）」，MIL 状态为点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p33:e1.  
- **lists_dtc**: 表 1-2 中故障码 U0131 对应的检测项目是「F-CAN 故障（仪表控制模块－ECM／PCM－EPS 控制单元）」，MIL 状态为点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p34:e1.  
- **lists_dtc**: 表 1-2 中故障码 U0155 对应的检测项目是「F-CAN 故障（ECM／PCM－仪表控制模块）」，MIL 状态为点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p34:e1.  
- **lists_dtc**: 表 1-2 中故障码 U0300 对应的检测项目是「PGM-FI 系统与 A／T 系统程序版本不匹配」，MIL 状态为点亮。  
  Source kind: `BOOK_TABLE_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p34:e1.  
- **has_note**: 表 1-2 注意①说明：用 HDS 诊断时在 PGM-FI 系统下会显示表中这些故障码；某些自动变速器故障码同样会点亮 MIL，所以 MIL 已点亮而 PGM-FI 系统读不到 DTC 时，要改选 A／T 系统去查自动变速器故障码。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p34:e2.  
- **has_note**: 表 1-2 注意②说明：新款本田各车系的 DTC 大体相同，仅个别车系存在差异，遇到差异要查对应车型的故障码表。  
  Source kind: `BOOK_BODY_DIRECT`; status: `EXTRACTED_UNCHECKED`; evidence: book:1AV72Vg9mGAgDnIR6qLglCTO7X8oZ2kR_:ev:p34:e2.  
