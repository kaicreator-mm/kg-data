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
