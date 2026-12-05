**Volume 02. Legged Robot Mechanics and Dynamics**

# 05. Center of Mass

## 05.01 Center of Mass Basics

![](images/image1.png){width="7.268055555555556in" height="7.268055555555556in"}

질량중심(Center of Mass, CoM)은 물체에 분포된 질량의 유효 위치를 나타내는 기본적인 기계적 특성이다. 사족보행 로봇(Quadruped Robot)에서 질량중심은 중력 하중(Gravitational Loading), 몸체 운동(Body Motion), 균형(Balance), 보행 안정성(Locomotion Stability)을 이해하기 위한 기준을 제공한다. 로봇은 수많은 기계 및 전기 구성요소로 이루어져 있지만, 전체 병진운동(Translational Motion)은 결합된 질량이 하나의 대표 지점에 집중되어 있다고 가정하여 분석할 수 있다.

질량중심은 로봇 시스템을 구성하는 모든 부품의 질량(Mass)과 공간적 위치(Spatial Position)에 의해 결정된다. 무거운 부품은 가벼운 부품보다 질량중심의 위치에 더 큰 영향을 미친다. 여러 강체(Rigid Body)로 구성된 시스템에서는 각 부품의 질량과 위치벡터(Position Vector)를 곱한 값을 모두 합산한 후 전체 질량으로 나누어 질량중심 위치를 계산한다. 이러한 관계는 질량 분포 분석(Mass Distribution Analysis)의 수학적 기초를 형성한다.

사족보행 로봇의 질량중심은 몸통(Torso), 다리(Legs), 구동기(Actuators), 배터리(Batteries), 센서(Sensors), 컴퓨팅 모듈(Computing Modules), 구조 프레임(Structural Frames), 추가 탑재하중(Payloads)에 따라 결정된다. 각 하위 시스템(Subsystem)은 자체 질량과 설치 위치에 따라 전체 질량 분포에 기여한다. 다리는 몸통에 대해 상대적으로 움직이므로 본체가 거의 일정한 자세를 유지하더라도 보행 중 로봇 전체의 질량중심은 지속적으로 변화한다.

질량중심(Center of Mass)과 로봇의 기하학적 중심(Geometric Center)은 명확히 구분해야 한다. 기하학적 중심은 물리적 치수에 의해 결정되지만, 질량중심은 실제 질량 분포에 의해 결정된다. 중앙에 배치된 섀시(Chassis)를 가진 로봇이라도 무거운 배터리, 모터 또는 검사 장비가 비대칭으로 설치되면 질량중심이 한쪽으로 치우칠 수 있다. 따라서 기하학적 대칭성(Geometric Symmetry)이 반드시 균형 잡힌 기계적 거동을 보장하지는 않는다.

질량중심은 일반적으로 정의된 좌표계(Coordinate System) 내에서 표현된다. 몸체 고정 좌표계(Body-Fixed Coordinate Frame)는 기계 설계에 편리한 기준을 제공하며, 세계 고정 좌표계(World-Fixed Coordinate Frame)는 운동 분석과 균형 평가에 활용된다. 질량중심 위치는 종방향(Longitudinal), 횡방향(Lateral), 수직방향(Vertical)에 해당하는 세 좌표로 표현된다. 기계 모델, 센서 측정값, 제어 알고리즘을 통합할 때 일관된 좌표 정의가 필수적이다.

일반적인 사족보행 로봇 구성에서 종방향 질량중심 좌표는 질량 분포가 앞다리(Front Legs)와 뒷다리(Rear Legs) 중 어느 쪽에 치우쳐 있는지를 나타낸다. 횡방향 좌표는 좌우 균형을 설명하며, 수직방향 좌표는 분포된 질량의 유효 높이를 나타낸다. 이러한 좌표는 중력 모멘트(Gravitational Moments), 요구 관절 토크(Required Joint Torques), 정지 및 보행 중 지지 발에 분배되는 지면반력(Ground Reaction Forces)에 영향을 미친다.

질량중심의 수직 위치는 몸체 기울기(Body Inclination)와 외부 교란(External Disturbances)에 대한 기계적 응답에 영향을 미치므로 특히 중요하다. 낮은 질량중심은 일반적으로 전도 경계(Tipping Edge)에 대한 동일한 수평 변위 조건에서 중력에 의한 전도 모멘트(Overturning Moment)를 감소시킨다. 그러나 전체 안정성은 발 배치, 접촉 조건, 몸체 형상, 능동 제어(Active Control)에도 영향을 받는다. 질량중심을 낮추는 것만으로 안정적인 작동을 보장할 수는 없다.

질량중심과 지지다각형(Support Polygon)의 관계는 정적 균형(Static Balance)을 평가하는 기본적인 방법을 제공한다. 지지다각형은 지면과 유효한 접촉을 유지하는 발들의 볼록껍질(Convex Hull)로 형성된다. 평탄한 지면의 이상적인 정적 조건에서는 질량중심의 수직 투영점(Vertical Projection)이 이 다각형 내부에 있을 때 일반적으로 중력 평형(Gravitational Equilibrium)이 가능하다. 다각형 경계까지의 거리는 기하학적 안정성 여유(Geometric Stability Margin)를 나타내는 유용한 지표가 된다.

네 발로 서 있는 상태(Four-Legged Standing)에서는 지지다각형이 일반적으로 네 접촉점을 연결한 영역을 포함한다. 한쪽 다리를 들어 올리면 나머지 세 발이 삼각형 지지 영역(Triangular Support Region)을 형성하므로 안정적인 질량중심 배치가 가능한 공간이 감소한다. 두 발만 접촉하는 경우 이상적인 점접촉 모델(Point-Contact Model)에서 지지 영역은 선분(Line Segment)이 되며, 일반적인 정적 균형은 매우 제한되고 동적 안정화(Dynamic Stabilization)에 대한 의존성이 증가한다.

사족보행 로봇의 운동을 분석할 때 정적 안정성(Static Stability)과 동적 안정성(Dynamic Stability)을 구분해야 한다. 정적 안정성은 관성 효과(Inertial Effects)가 무시할 수 있을 정도로 작고 중력이 평형 조건을 지배한다고 가정한다. 동적 안정성은 가속도(Acceleration), 각운동량(Angular Momentum), 지면반력, 변화하는 접촉 구성을 고려한다. 로봇의 질량중심 투영점이 순간적인 지지다각형 밖에 있더라도 운동과 접촉력을 제어할 수 있다면 동적 균형을 유지할 수 있다.

질량중심은 로봇의 가속(Acceleration)과 감속(Deceleration)에 대한 응답에도 영향을 미친다. 뉴턴의 제2법칙(Newton\'s Second Law)에 따르면 전체 질량중심의 가속도는 외력의 합력(Resultant External Force)을 전체 질량으로 나눈 값으로 결정된다. 사족보행 로봇에서는 발에서 발생하는 지면반력이 이러한 운동을 제어하는 주요 수단이다. 따라서 협조된 다리 힘(Coordinated Leg Forces)은 로봇의 가속, 제동, 회전, 균형 유지 방식을 결정한다.

중력(Gravitational Force)은 질량중심을 통해 작용하며 지지 접촉점에 대한 모멘트(Moment)를 발생시킨다. 질량중심이 지지 기준점(Support Reference)에서 수평으로 벗어나면 중력은 로봇의 무게와 해당 모멘트 암(Moment Arm)에 비례하는 모멘트를 생성한다. 이러한 관계는 질량 분포가 전도 거동(Tipping Behavior), 구동기 하중(Actuator Loading), 경사면에서 자세를 유지하는 데 필요한 기계적 노력에 큰 영향을 미치는 이유를 설명한다.

질량중심(Center of Mass)과 압력중심(Center of Pressure, CoP)은 서로 관련되어 있지만 서로 다른 물리량을 나타낸다. 질량중심은 로봇의 질량 분포를 설명하는 반면, 압력중심은 적절한 접촉 가정하에서 합성 수직 접촉력(Resultant Normal Contact Force)이 작용하는 유효 지점을 나타낸다. 두 지점의 상대적 위치는 균형 거동을 이해하는 데 도움이 되지만, 가속 운동이나 상당한 관성 효과가 존재하는 상황에서는 일반적으로 일치하지 않는다.

사족보행 이동(Quadruped Locomotion)에서 질량중심은 몸통과 다리의 협조 운동에 의해 생성되는 궤적(Trajectory)을 따라 이동한다. 걷기(Walking) 중에는 다른 다리를 들어 올리기 전에 지지 발 쪽으로 질량을 이동시킬 수 있다. 트로팅(Trotting)에서는 대각선 다리 쌍(Diagonal Leg Pairs)이 교대로 지지 조건을 형성하므로 몸체 가속도와 접촉력의 협조 제어가 필요하다. 이러한 보행 유형별 변화는 전체 운동 주기에서 질량중심 거동을 고려해야 하는 이유를 보여준다.

질량중심은 로봇의 중심동역학(Centroidal Dynamics)과 밀접하게 관련된다. 중심동역학은 시스템 질량중심을 기준으로 전체 선운동량(Linear Momentum)과 각운동량(Angular Momentum)이 어떻게 변화하는지를 설명한다. 선운동량은 전체 질량과 질량중심 속도에 따라 결정되며, 각운동량은 몸통과 관절로 연결된 다리의 회전운동도 반영한다. 이 체계는 상세한 다물체 역학(Multibody Mechanics)과 단순화된 보행 제어 모델을 연결하는 중요한 기반을 제공한다.

단순화된 사족보행 모델(Simplified Quadruped Model)은 종종 몸통을 질량중심이 거의 고정된 주요 강체(Dominant Rigid Body)로 취급한다. 이러한 근사는 계산 복잡도(Computational Complexity)를 줄이고 초기 제어 개발을 지원할 수 있다. 그러나 다리 질량이 크거나 관절 구성이 크게 변하거나 무거운 탑재하중이 섀시에 대해 상대적으로 움직이는 경우 정확도가 낮아진다. 따라서 근사의 적절성은 의도된 운용 조건에 따라 평가해야 한다.

질량 분포는 균형뿐 아니라 회전관성(Rotational Inertia)에도 영향을 미친다. 전체 질량과 질량중심 위치가 동일한 두 로봇이라도 질량중심 주변의 질량 분포가 다르면 각가속도(Angular Acceleration)에 대한 저항이 달라질 수 있다. 관성텐서(Inertia Tensor)는 이러한 회전 특성을 설명하며 피치(Pitch), 롤(Roll), 요(Yaw) 동역학을 예측하는 데 필수적이다. 따라서 정확한 기계적 분석에는 질량중심 정보와 회전관성 특성이 모두 필요하다.

배터리와 구동기의 배치는 사족보행 로봇의 기계적 아키텍처(Mechanical Architecture)에서 중요한 고려사항이다. 배터리는 전체 질량에서 상당한 비중을 차지하는 경우가 많으므로 설치 위치가 큰 영향을 미친다. 무거운 부품을 몸체 중앙 영역 가까이에 배치하면 바람직하지 않은 질량 편차를 줄이고 회전 응답성(Rotational Responsiveness)을 개선할 가능성이 있다. 그러나 패키징(Packaging), 냉각(Cooling), 접근성(Accessibility), 구조적 무결성(Structural Integrity), 전기적 통합(Electrical Integration) 등의 제약도 함께 고려해야 한다.

산업용 검사 사족보행 로봇(Industrial Inspection Quadruped)은 임무에 따라 탑재하중 구성이 달라질 수 있으므로 추가적인 질량중심 고려가 필요하다. 열화상 카메라(Thermal Cameras), 라이다(LiDAR), 가스 감지기(Gas Detectors), 음향 센서(Acoustic Sensors), 검사 장비(Inspection Instruments)는 장착 위치에 따라 질량 분포를 변화시킨다. 몸통 위에 설치된 장비는 질량중심을 높일 수 있으며, 전방에 장착된 장비는 종방향 불균형을 유발하고 특정 다리의 하중을 증가시킬 수 있다.

따라서 탑재하중 설치(Payload Installation)는 독립적인 기계 부착 작업이 아니라 전체 로봇 시스템의 일부로 평가해야 한다. 비교적 가벼운 장비라도 기존 질량중심에서 멀리 설치되면 상당한 모멘트를 발생시킬 수 있다. 확장형 센서 브래킷(Extended Sensor Brackets), 검사 로봇팔(Inspection Arms), 높게 설치된 스캐닝 장치(Elevated Scanning Assemblies)는 설치 형상이 중력 하중과 관련된 유효 모멘트 암을 증가시키므로 특히 중요하다.

질량중심은 로봇이 자세를 변경하는 정상적인 운용 과정에서도 이동할 수 있다. 웅크리기(Crouching), 다리 신장(Leg Extension), 몸통 회전(Torso Rotation), 관절형 검사 장비의 이동은 개별 질량의 위치를 변화시킨다. 이러한 변화는 질량중심과 관성텐서 모두에 영향을 미친다. 따라서 정상적인 기립 자세(Nominal Standing Posture)에서 기계적으로 균형 잡힌 구성이라도 등반, 회전, 장애물 통과 과정에서는 서로 다른 안정성 특성을 나타낼 수 있다.

질량중심에 대한 이해는 계단(Stairs), 경사로(Ramps), 불규칙한 산업 현장 표면(Irregular Industrial Surfaces)에서 작동하는 로봇에 특히 중요하다. 경사진 지형에서는 몸체 방향이 변화함에 따라 질량중심의 수직 투영점이 발 접촉 형상에 대해 이동한다. 이로 인해 중력 모멘트와 지지력 분포가 변화한다. 따라서 안정적인 운용을 위해서는 지형 경사(Terrain Inclination), 접촉 위치(Contact Locations), 이용 가능한 마찰력(Friction Availability), 로봇의 순간 자세(Instantaneous Posture)를 고려해야 한다.

기계 설계자는 부품 배치(Component Placement), 구조 형상(Structural Geometry), 하위 시스템 통합(Subsystem Integration)을 통해 질량중심 위치를 조정할 수 있다. 무거운 부품을 몸통 내부에 집중시키고 적절한 좌우 대칭성을 유지하며 불필요하게 높은 위치의 질량을 피하는 것은 일반적인 설계 원칙이다. 그러나 질량중심 최적화(CoM Optimization)는 구동기 작업공간(Actuator Workspace), 지상고(Ground Clearance), 열관리(Thermal Management), 검사 시야(Inspection Visibility), 유지보수 접근성(Maintenance Accessibility), 운용 요구사항과 양립해야 한다.

질량중심은 공학적 검증(Engineering Validation)을 위한 중요한 기준이기도 하다. 계산된 질량중심은 제어된 지지 반력(Controlled Support Reactions), 중량 측정 장치(Weighing Arrangements), 적절한 계측 시험 지그(Instrumented Test Fixtures)를 통해 얻은 실험 측정값과 비교할 수 있다. 예측값과 측정값의 차이는 부정확한 부품 질량 데이터, 조립 편차(Assembly Variations), 문서화되지 않은 탑재하중, 상세 동역학 분석 전에 수정해야 할 모델링 가정(Modeling Assumptions)을 드러낼 수 있다.

질량중심 불확실성(CoM Uncertainty)은 부품 질량, 장착 위치, 운용 구성이 정확하게 알려지지 않은 경우 중요해진다. 제조 공차(Manufacturing Tolerances), 케이블 배선(Cable Routing), 교체형 배터리(Interchangeable Batteries), 현장 설치 액세서리(Field-Installed Accessories)는 공칭 설계(Nominal Design)에서 벗어나는 편차를 발생시킬 수 있다. 따라서 엔지니어는 특히 안정성 여유가 작거나 지면 접촉이 감소하는 구성에서 추정 질량중심과 가능한 변동 범위를 구분해야 한다.

실용적인 사족보행 로봇 공학(Quadruped Engineering)에서 질량중심은 기계 설계(Mechanical Design), 다물체 동역학(Multibody Dynamics), 보행 계획(Locomotion Planning), 균형 제어(Balance Control)를 연결하는 공통 기준을 제공한다. 질량중심 위치는 중력 하중, 지지력 분포, 구동기 요구사항, 교란에 대한 응답에 영향을 미친다. 이러한 관계를 이해하는 것은 이후 질량중심 모델링(CoM Modeling), 추정(Estimation), 안정성 분석(Stability Analysis), 궤적 계획(Trajectory Planning), 제어 개발(Control Development)의 기초가 된다.

신뢰성 높은 사족보행 로봇 설계에서는 질량중심을 초기 조립 과정에서만 결정되는 고정된 지점이 아니라 구성에 따라 변화하는 시스템 특성(Configuration-Dependent System Property)으로 취급해야 한다. 정확한 질량 특성 분석(Mass Characterization), 일관된 좌표 규약(Coordinate Conventions), 적절한 동역학 모델(Dynamic Models), 실험적 검증(Experimental Verification)을 통해 전체 운용 범위(Operating Envelope)에서 질량중심의 영향을 평가할 수 있다. 이러한 기본 원리는 기계적으로 효율적이고 제어 가능하며 견고한 산업용 검사 로봇(Industrial Inspection Robots)의 개발을 뒷받침한다.

## 05.02 CoM Modeling

![](images/image2.png){width="7.268055555555556in" height="7.268055555555556in"}

질량중심 모델링(Center of Mass Modeling, CoM Modeling)은 로봇 시스템의 질량 분포(Mass Distribution)를 수학적으로 표현하고, 기계적 구성(Mechanical Configuration)에 따라 전체 질량의 중심 위치가 어떻게 변화하는지를 결정하는 과정이다. 사족보행 로봇(Quadruped Robot)에서 정확한 질량중심 모델링은 안정성 분석(Stability Analysis), 동역학 시뮬레이션(Dynamic Simulation), 보행 계획(Gait Planning), 전신 제어(Whole-Body Control)를 지원한다. 모델은 전체 질량을 영구적으로 고정된 하나의 지점으로 취급하는 대신 로봇의 관절형 구조(Articulated Structure)를 반영해야 한다.

사족보행 로봇은 중앙 몸통(Central Torso)과 상호 연결된 강체 링크(Rigid Links)로 구성된 다물체 시스템(Multibody System)으로 표현할 수 있다. 각 링크는 정의된 질량(Mass), 국부 질량중심(Local Center of Mass), 관성텐서(Inertia Tensor)를 가진다. 로봇 전체의 질량중심은 현재 기계적 구성에 따라 이러한 개별 특성을 결합하여 계산한다. 이러한 표현은 관절 위치(Joint Positions), 기계적 형상(Mechanical Geometry), 로봇 전체의 공간적 질량 분포(Spatial Mass Distribution) 사이에 직접적인 관계를 형성한다.

질량중심 모델링의 수학적 기초는 구성요소 위치의 질량 가중평균(Mass-Weighted Average)이다. 여러 강체로 구성된 로봇의 전체 질량중심 위치는 r_CoM = (Σ m_i r_i) / M으로 표현된다. 여기서 m_i는 i번째 구성요소의 질량, r_i는 공통 좌표계(Common Coordinate Frame)에서 해당 구성요소의 질량중심 위치, M은 로봇의 전체 질량을 의미한다. 모든 구성요소의 위치가 일관되게 좌표 변환되면 이 관계식은 관절형 구성에서도 유효하다.

좌표 변환(Coordinate Transformations)은 개별 구성요소의 질량중심이 일반적으로 국부 기준 좌표계(Local Reference Frames)에서 정의되기 때문에 필수적이다. 변환행렬(Transformation Matrix)은 로봇 기준 좌표계(Robot Base Frame) 또는 세계 좌표계(World Frame)에 대한 각 링크의 위치와 방향을 나타낸다. 순기구학(Forward Kinematics)은 관절 좌표(Joint Coordinates)로부터 이러한 변환을 계산한다. 계산된 변환을 국부 질량중심 좌표에 적용하면 전체 질량중심을 계산하기 전에 모든 구성요소의 전역 위치를 얻을 수 있다.

사족보행 로봇의 구성벡터(Configuration Vector)는 일반적으로 부유 기저 자세(Floating-Base Pose)와 모든 구동 관절(Actuated Joints)의 위치를 포함한다. 부유 기저(Floating Base)는 몸통의 병진운동(Translational Motion)과 회전운동(Rotational Motion)을 나타내며, 관절 좌표는 다리의 관절 운동(Leg Articulation)을 설명한다. 따라서 전체 질량중심 모델은 로봇 구성의 비선형 함수(Nonlinear Function)가 된다. 이러한 관계를 통해 기립, 보행, 회전, 웅크리기, 장애물 통과 중 질량중심의 이동을 예측할 수 있다.

부유 기저 표현(Floating-Base Representation)은 사족보행 로봇의 몸통이 지면에 영구적으로 구속되어 있지 않기 때문에 특히 중요하다. 고정 기저 산업용 로봇팔(Fixed-Base Industrial Manipulators)과 달리 사족보행 로봇은 본체가 자유롭게 병진 및 회전하는 동안 변화하는 접촉 조건(Changing Contact Conditions)을 통해 이동한다. 따라서 질량중심 모델은 운동 계획(Motion Planning)과 안정성 평가에서 오류를 방지하기 위해 몸통 좌표계와 세계 좌표계에서 표현된 위치를 구분해야 한다.

정확한 질량 매개변수(Mass Parameters)는 일반적으로 컴퓨터 지원 설계(Computer-Aided Design, CAD) 모델, 구성요소 사양(Component Specifications), 물리적 측정(Physical Measurements)을 통해 얻는다. CAD 조립체(CAD Assemblies)는 지정된 재료 밀도(Material Densities)를 기반으로 링크 질량, 국부 질량중심, 관성텐서를 추정한다. 그러나 단순화된 형상, 누락된 케이블, 체결부품, 접착제, 내부 전자장치는 오차를 발생시킬 수 있다. 모델 정확도는 기초 질량 특성 데이터(Mass-Property Data)의 완전성과 신뢰성에 따라 결정된다.

몸통(Torso)은 일반적으로 배터리, 컴퓨팅 하드웨어(Computing Hardware), 구조 요소(Structural Elements), 전자 하위 시스템(Electronic Subsystems)을 포함하므로 사족보행 로봇 전체 질량에서 상당한 비중을 차지한다. 내부 구성요소가 고정되어 있다면 몸통의 국부 질량중심은 일정하다고 근사할 수 있다. 그러나 교체형 배터리(Interchangeable Batteries), 모듈형 탑재장비(Modular Payloads), 이동 가능한 검사 장비(Movable Inspection Equipment)는 몸통의 질량 분포를 변화시킬 수 있다. 이러한 변화는 무시하지 않고 설정 가능한 질량 매개변수(Configurable Mass Parameters)로 표현해야 한다.

다리 모델링(Leg Modeling)은 구성에 따라 달라지는 질량 이동(Configuration-Dependent Mass Movement)에 더 많은 주의가 필요하다. 각 다리는 일반적으로 고관절(Hip), 대퇴부(Thigh), 하퇴부(Lower Leg) 조립체와 모터(Motors), 변속장치(Transmissions), 베어링(Bearings), 구조 링크(Structural Links)로 구성된다. 관절이 회전하면 이러한 질량의 공간적 위치가 몸통에 대해 변화한다. 개별 다리 링크가 비교적 가볍더라도 결합된 움직임은 비대칭 자세(Asymmetric Postures)나 빠른 보행 중 전체 질량중심에 영향을 미칠 수 있다.

구동기 배치(Actuator Placement)는 질량중심 모델의 복잡도와 정확도에 상당한 영향을 미친다. 고관절 근처에 위치한 모터는 질량을 몸통 주변에 집중시키지만, 무릎이나 원위 관절(Distal Joints)에 장착된 모터는 다리의 이동 질량(Moving Mass)을 증가시킨다. 원격 구동(Remote Actuation)과 링크 기반 동력전달장치(Linkage-Based Transmissions)는 관절 기능을 유지하면서 질량을 재분배할 수 있다. 물리적으로 의미 있는 질량중심 예측을 위해 이러한 아키텍처 차이를 강체 모델(Rigid-Body Model)에 반영해야 한다.

질량중심 자코비안(CoM Jacobian)은 일반화 속도(Generalized Velocities)와 질량중심 속도(Center-of-Mass Velocity) 사이의 수학적 관계를 제공한다. 이는 일관된 속도 표현(Velocity Representation)하에서 일반화 좌표(Generalized Coordinates)에 대해 질량중심 위치를 미분하여 얻는다. 이 자코비안을 통해 엔지니어는 협조된 관절 운동(Coordinated Joint Movements)이 질량중심 운동에 어떻게 기여하는지 계산할 수 있다. 또한 속도 수준 제어(Velocity-Level Control), 궤적 최적화(Trajectory Optimization), 전신 운동 제약조건(Whole-Body Motion Constraints)의 수립을 지원한다.

질량중심 가속도(CoM Acceleration)는 구성에 따라 변화하는 자코비안의 변화를 고려하면서 속도 관계식을 미분하여 도출할 수 있다. 결과식은 일반화 가속도(Generalized Accelerations)와 속도를 로봇 질량중심의 가속도에 연결한다. 이러한 정보는 뉴턴의 제2법칙(Newton\'s Second Law)에 따라 외력이 질량중심 가속도를 결정하기 때문에 중요하다. 따라서 정확한 가속도 모델링은 관절 수준 동역학(Joint-Level Dynamics)과 접촉력 제어(Contact-Force Control)를 연결하는 데 기여한다.

단순화된 단일 강체 모델(Single-Rigid-Body Model)은 상세한 질량 재분포보다 계산 효율성(Computational Efficiency)이 중요한 경우 자주 사용된다. 이 접근법에서는 로봇을 전체 질량의 대부분을 가진 강체 몸통(Rigid Torso)으로 근사하고, 다리의 기여를 무시하거나 근사적으로 표현한다. 이러한 모델은 실시간 보행 계획(Real-Time Locomotion Planning)과 모델 예측 제어(Model Predictive Control, MPC)를 지원할 수 있지만, 다리 운동이나 탑재하중 이동이 질량 분포를 크게 변화시키는 경우 한계가 중요해진다.

더 상세한 다물체 모델(Multibody Models)은 개별 링크의 질량과 기구학(Kinematics)을 유지한다. 이러한 모델은 다리 관절 운동, 몸체 자세 변화, 이동 가능한 장비로 인해 발생하는 질량중심 이동을 표현할 수 있다. 특히 고충실도 시뮬레이션(High-Fidelity Simulation), 기계 설계 검증(Mechanical Design Verification), 고급 전신 제어(Advanced Whole-Body Control)에 유용하다. 그러나 모델의 상세도가 증가하면 추가적인 매개변수, 계산 요구사항, 질량 특성 식별(Mass-Property Identification) 과정에서의 오류 가능성도 증가한다.

질량중심 모델링은 로봇의 관성 표현(Inertia Representation)과도 일관성을 유지해야 한다. 질량중심 위치는 구성요소 위치의 질량 가중평균으로 계산되지만, 회전 동역학(Rotational Dynamics)은 해당 지점을 중심으로 질량이 어떻게 분포하는지에 따라 결정된다. 전체 로봇의 관성텐서는 개별 링크의 관성을 변환하고 평행축 정리(Parallel-Axis Theorem)를 적용하여 구성할 수 있다. 이는 중심동역학(Centroidal Dynamics)과 각운동량(Angular Momentum) 계산을 위한 일관된 기반을 제공한다.

접촉 형상(Contact Geometry)은 질량중심 자체를 계산하는 데 직접 필요하지 않지만, 균형과 관련된 의미를 해석할 때 필수적이다. 계산된 질량중심은 수평면(Horizontal Plane)에 투영하거나 지형에 따라 달라지는 지지 영역(Terrain-Dependent Support Regions)을 기준으로 평가할 수 있다. 이러한 기하학적 관계는 특정 구성이 정적 평형(Static Equilibrium)과 양립할 수 있는지를 판단하는 데 도움이 된다. 동적 균형 분석(Dynamic Balance Analysis)에는 운동량, 접촉력, 가속도 효과도 추가로 필요하다.

산업용 검사 사족보행 로봇(Industrial Inspection Quadrupeds)에서는 탑재하중 모델링(Payload Modeling)이 중요한 공학적 고려사항이다. 카메라(Cameras), 라이다 센서(LiDAR Sensors), 열화상 장치(Thermal Imaging Devices), 음향 계측기(Acoustic Instruments), 가스 감지 모듈(Gas Detection Modules)은 임무 요구사항에 따라 서로 다른 위치에 설치될 수 있다. 각 탑재장비는 질량과 장착 변환(Mounting Transformation)으로 표현해야 한다. 이러한 접근법을 통해 전체 기계 모델을 다시 구성하지 않고도 동일한 기본 로봇 모델에 여러 검사 구성을 적용할 수 있다.

이동 가능한 탑재장비(Movable Payloads)는 작동 중 위치가 변하는 경우 추가적인 구성 변수(Configuration Variables)가 필요하다. 검사 로봇팔(Inspection Arm), 회전형 센서 마스트(Rotating Sensor Mast), 확장형 측정 장치(Extendable Measurement Mechanism)는 전체 질량에서 차지하는 비율이 작더라도 질량중심을 크게 이동시킬 수 있다. 따라서 모델링 체계는 탑재장비의 관절 운동(Payload Articulation)과 작동 한계(Operating Limits)를 포함해야 한다. 이러한 통합은 장애물, 계단, 높은 플랫폼 근처에서 검사 작업을 수행할 때 특히 중요하다.

질량 특성 불확실성(Mass-Property Uncertainty)은 모델 개발 과정에서 고려해야 한다. 구성요소 공차(Component Tolerances), 제조 편차(Manufacturing Differences), 케이블 배치(Cable Placement), 현장 개조(Field Modifications)는 실제 질량 분포가 공칭 CAD 값(Nominal CAD Values)에서 벗어나게 할 수 있다. 엔지니어는 이러한 불확실성을 매개변수 범위(Parameter Ranges) 또는 대체 구성(Alternative Configurations)으로 표현할 수 있다. 이후 민감도 분석(Sensitivity Analysis)을 통해 예측된 질량중심 위치와 안정성 여유(Stability Margins)에 가장 큰 영향을 미치는 질량과 장착 위치를 식별한다.

실험적 검증(Experimental Validation)은 수학적 질량중심 모델이 실제 로봇을 적절하게 표현하는지 판단하는 데 필요하다. 정적 중량 측정(Static Weighing Measurements), 제어된 지지 반력(Controlled Support Reactions), 알려진 자세 구성(Known Posture Configurations)은 기준 데이터를 제공할 수 있다. 여러 관절 구성에서 수집한 측정값은 링크 질량이나 국부 질량중심 위치의 오류를 발견하는 데 도움이 된다. 모델 예측과 실험 결과가 일치하면 후속 시뮬레이션 및 제어 응용에 대한 신뢰도가 높아진다.

질량중심 모델은 일반적으로 로봇 기술 형식(Robot Description Formats)과 동역학 소프트웨어(Dynamics Software)에 통합된다. 통합 로봇 기술 형식(Unified Robot Description Format, URDF) 파일은 링크 질량, 국부 관성 원점(Local Inertial Origins), 관성텐서를 정의할 수 있으며, 로보틱스 라이브러리(Robotics Libraries)는 이러한 매개변수를 사용하여 순기구학과 시스템 질량 특성(System Mass Properties)을 계산한다. 기계 설계 모델과 소프트웨어 구현 사이의 불일치를 방지하려면 일관된 좌표 규약(Coordinate Conventions)과 물리적으로 유효한 관성 매개변수(Inertia Parameters)가 필수적이다.

모델 충실도(Model Fidelity)는 의도된 공학적 작업에 따라 선택해야 한다. 초기 아키텍처 연구(Preliminary Architecture Studies)에는 대략적인 구성요소 질량과 설치 위치만 필요할 수 있지만, 안정성 검증(Stability Validation)과 동적 제어(Dynamic Control)에는 더 정확한 다물체 표현(Multibody Representations)이 요구된다. 실시간 응용(Real-Time Applications)에서는 상세한 기계 모델에서 도출한 축소차수 모델(Reduced-Order Models)을 사용할 수 있다. 이러한 모델링 수준 사이의 일관성을 유지하면 시뮬레이션에서 실제 장비 배치(Physical Deployment)로 전환할 때 발생하는 오류를 줄일 수 있다.

효과적인 질량중심 모델링 작업 흐름(CoM Modeling Workflow)은 검증된 기계 조립체(Verified Mechanical Assembly)와 명확하게 정의된 좌표계에서 시작된다. 구성요소의 질량 특성을 할당하고, 기구학적 변환(Kinematic Transformations)을 설정하며, 대표적인 구성(Representative Configurations) 전반에서 시스템 질량중심을 계산한다. 이후 예측 결과를 물리적 측정값과 비교하고 필요한 부분을 개선한다. 이러한 반복 과정(Iterative Process)은 기계 설계 결정과 예상되는 로봇 거동 사이에 추적 가능한 관계(Traceable Relationship)를 형성한다.

궁극적으로 질량중심 모델링은 기계적 구성이 사족보행 로봇의 균형과 운동에 어떤 영향을 미치는지 이해하기 위한 정량적 기반(Quantitative Foundation)을 제공한다. 구성요소 질량 특성(Component Mass Properties), 관절형 기구학(Articulated Kinematics), 좌표 변환(Coordinate Transformations), 실험적 검증을 통합함으로써 엔지니어는 전체 운용 범위(Operating Envelope)에서 질량중심 이동을 예측할 수 있다. 이러한 모델은 신뢰성 높은 산업용 검사 로봇(Industrial Inspection Robots)을 위한 후속 질량중심 추정(CoM Estimation), 안정성 분석(Stability Analysis), 궤적 계획(Trajectory Planning), 제어 개발(Control Development)을 지원한다.

## 05.03 CoM Estimation

![](images/image3.png){width="7.268055555555556in" height="7.268055555555556in"}

질량중심 추정(Center of Mass Estimation, CoM Estimation)은 기계적 모델(Mechanical Models), 센서 측정값(Sensor Measurements), 관측된 운동(Observed Motion)을 이용하여 로봇 전체 질량의 실제 중심 위치를 결정하는 과정이다. 사전에 정의된 질량 특성에 의존하는 공칭 질량중심 모델링(Nominal CoM Modeling)과 달리, 추정 과정은 불확실성(Uncertainty)과 물리적 구성(Physical Configuration)의 변화를 고려한다. 사족보행 로봇(Quadruped Robots)에서 신뢰성 높은 질량중심 추정은 균형 제어(Balance Control), 보행 계획(Locomotion Planning), 탑재하중 관리(Payload Management), 운용 안전성(Operational Safety)을 지원한다.

사족보행 로봇의 실제 질량중심은 제조 공차(Manufacturing Tolerances), 구성요소 교체(Component Replacements), 케이블 배선(Cable Routing), 추가 검사 장비(Inspection Equipment)로 인해 이론적 값과 다를 수 있다. 기계 설계가 변경되지 않더라도 부정확한 링크 질량 매개변수(Link Mass Parameters)는 체계적인 추정 오차(Systematic Estimation Errors)를 발생시킬 수 있다. 따라서 질량중심 추정은 공칭 CAD 기반 질량 분포(Nominal CAD-Derived Mass Distributions)에만 의존하지 않고 기존 기계적 지식(Prior Mechanical Knowledge)과 실험적 증거(Experimental Evidence)를 결합해야 한다.

모델 기반 추정(Model-Based Estimation)은 개별 링크 질량(Link Masses), 국부 질량중심(Local Mass Centers), 측정된 관절 구성(Measured Joint Configurations)을 이용하여 전체 질량중심을 계산한다. 관절 엔코더(Joint Encoders)는 순기구학(Forward Kinematics)에 필요한 각도 위치를 제공하며, 로봇의 부유 기저 자세(Floating-Base Pose)는 세계 기준 좌표계(World Reference Frame)로의 변환을 결정한다. 계산된 질량중심 위치는 다리 관절이 움직임에 따라 지속적으로 변화하므로 추정기는 구성에 따른 질량 재분포(Configuration-Dependent Mass Redistribution)를 추적할 수 있다.

수학적 관계는 질량 가중 위치 방정식(Mass-Weighted Position Equation)인 r_CoM = (Σ m_i r_i) / M을 따른다. 여기서 m_i는 개별 구성요소의 질량, r_i는 공통 좌표계(Common Coordinate System)에서의 위치, M은 로봇의 전체 질량을 나타낸다. 추정 응용에서는 불확실한 질량 매개변수(Uncertain Mass Parameters)와 측정된 관절 위치(Measured Joint Positions)를 이 식에 반영한다. 결과 추정값은 채택된 모델과 측정 가정(Measurement Assumptions)하에서 얻을 수 있는 최선의 근삿값(Best Available Approximation)을 나타낸다.

관절 엔코더 측정값(Joint Encoder Measurements)은 다리 구성(Leg Configuration)에 대한 직접적인 정보를 제공하므로 필수적이다. 그러나 엔코더 데이터만으로는 알려지지 않은 구성요소 질량을 결정하거나 기계적 모델의 모든 오류를 수정할 수 없다. 정확한 추정에는 보정된 관절 오프셋(Calibrated Joint Offsets), 일관된 좌표 변환(Coordinate Transformations), 신뢰성 높은 링크 형상(Link Geometry)도 필요하다. 엔코더 잡음(Encoder Noise), 백래시(Backlash), 구조적 컴플라이언스(Structural Compliance)는 특히 빠른 운동이나 높은 하중이 작용하는 상황에서 추가적인 불확실성을 발생시킬 수 있다.

관성측정장치(Inertial Measurement Unit, IMU)는 몸체 방향(Body Orientation), 각속도(Angular Velocity), 비중력 가속도(Specific Force)에 관한 보완적인 정보를 제공한다. 이러한 측정값은 질량중심 위치를 전역 좌표계(Global Frame)에서 표현하는 데 필요한 부유 기저 상태(Floating-Base State)를 추정하는 데 도움이 된다. 그러나 IMU는 질량중심 위치를 직접 측정하지 않는다. IMU의 기여도는 센서 보정(Sensor Calibration), 자세 추정(Orientation Estimation), 동역학 모델링(Dynamic Modeling), 병진운동을 제한하는 추가 측정값의 가용성에 따라 결정된다.

지면반력 측정(Ground Reaction Force Measurements)은 질량중심 추정을 위한 또 다른 중요한 정보원이다. 힘 감지 발(Force-Sensitive Feet), 관절 토크 센서(Joint Torque Sensors), 구동기 전류 측정(Actuator Current Measurements)은 지면 접촉을 통해 전달되는 힘을 추론하는 데 도움이 된다. 정적 평형(Static Equilibrium) 상태에서는 측정된 접촉력(Contact Forces)과 모멘트(Moments)가 로봇의 질량 분포로 인해 발생하는 중력 하중(Gravitational Loading)을 제한한다. 동적 운동 중에는 관성력(Inertial Forces)과 각운동량 변화(Angular Momentum Changes)도 고려해야 한다.

정적 질량중심 추정(Static CoM Estimation)은 로봇을 알려진 자세(Known Posture)로 배치하고 지지하는 발에서 발생하는 반력(Support Reactions)을 측정하여 수행할 수 있다. 평탄한 지면에서 시스템이 정지해 있다면 전체 수직 반력(Total Vertical Reaction)은 로봇의 무게와 같다. 측정된 접촉력의 분포를 이용하면 모멘트 평형(Moment Equilibrium)을 통해 질량중심의 수평 투영점(Horizontal CoM Projection)을 결정할 수 있다. 완전한 3차원 위치를 복원하려면 여러 제어된 자세 또는 추가 측정 구성이 필요하다.

동적 질량중심 추정(Dynamic CoM Estimation)은 로봇이 가속도(Acceleration), 변화하는 접촉 조건(Changing Contact Conditions), 회전운동(Rotational Motion)을 경험하기 때문에 더 어렵다. 뉴턴의 제2법칙(Newton\'s Second Law)에 따라 외력의 합력(Resultant External Force)은 질량중심 가속도를 결정한다. 추정된 지면반력과 관성 측정값(Inertial Measurements), 운동 정보(Motion Information)를 결합하면 추정기는 질량중심 속도와 위치의 변화를 제한할 수 있다. 그러나 적분 드리프트(Integration Drift)와 측정 불확실성(Measurement Uncertainty)을 보정하기 위한 메커니즘이 필요하다.

상태 추정 기법(State Estimation Techniques)은 서로 다른 종류의 센서 정보를 결합하기 위한 체계적인 프레임워크를 제공한다. 확장 칼만 필터(Extended Kalman Filter, EKF)는 비선형 운동 모델(Nonlinear Motion Model)을 이용하여 상태를 예측하고 사용 가능한 측정값으로 예측 결과를 보정함으로써 질량중심 관련 상태를 추정할 수 있다. 상태벡터(State Vector)에는 질량중심 위치, 속도, 센서 바이어스(Sensor Biases), 선택된 질량 매개변수가 포함될 수 있다. 그 구조는 어떤 물리량이 관측 가능한지와 사용 가능한 계산 자원(Computational Resources)에 따라 결정된다.

무향 칼만 필터(Unscented Kalman Filter, UKF)는 비선형 관계(Nonlinear Relationships)가 중요한 경우 사용할 수 있는 대안이다. UKF는 주로 국부 선형화(Local Linearization)에 의존하는 대신 대표적인 시그마 포인트(Sigma Points)를 비선형 모델을 통해 전파한다. 이 접근법은 특정 추정 문제에서 근사 정확도(Approximation Accuracy)를 향상시킬 수 있지만 계산 요구사항이 증가할 수 있다. 필터 선택에서는 모델 충실도(Model Fidelity), 측정 품질(Measurement Quality), 수치적 안정성(Numerical Stability), 실시간 실행 제약조건(Real-Time Execution Constraints)을 고려해야 한다.

최적화 기반 추정(Optimization-Based Estimation)은 일련의 측정값을 이용하여 질량중심 상태와 불확실한 매개변수를 동시에 추론할 수 있다. 이동 구간 추정(Moving Horizon Estimation, MHE)은 제한된 길이의 센서 관측 이력(Sensor Observation History), 동역학 제약조건(Dynamic Constraints), 사전 정보(Prior Information)를 이용하여 이 문제를 구성한다. 접촉 조건(Contact Conditions)과 매개변수 경계(Parameter Bounds)를 명시적으로 포함할 수 있다는 장점이 있다. 그러나 이러한 방법을 고주파 사족보행 제어 시스템(High-Frequency Quadruped Control Systems)에 적용하기 전에는 계산 복잡도와 솔버 수렴성(Solver Convergence)을 평가해야 한다.

접촉 상태 추정(Contact-State Estimation)은 지면반력이 실제로 로봇을 지지하는 발에 따라 달라지므로 질량중심 추정과 밀접하게 관련된다. 발이 기하학적으로 지면에 가까워 보이더라도 의미 있는 하중을 지지하지 않을 수 있다. 따라서 신뢰성 높은 추정에는 발 위치(Foot Position), 관절 토크(Joint Torque), 접촉력(Contact Force), 운동 정보를 결합하는 것이 유리하다. 잘못된 접촉 분류(Incorrect Contact Classification)는 추론된 지지력을 왜곡하고 질량중심 관련 동적 추정의 정확도를 저하시킬 수 있다.

탑재하중 변화(Payload Changes)는 산업용 검사 사족보행 로봇(Industrial Inspection Quadrupeds)에서 질량중심 변동의 주요 원인이다. 열화상 카메라(Thermal Cameras), 라이다 센서(LiDAR Sensors), 가스 감지기(Gas Detectors), 교체형 검사 모듈(Interchangeable Inspection Modules)은 전체 질량과 질량 분포를 모두 변화시킬 수 있다. 탑재하중의 질량과 장착 위치를 알고 있다면 추정기는 공칭 질량중심을 해석적으로 갱신할 수 있다. 알려지지 않은 탑재하중 특성은 충분한 정보를 제공하는 측정값과 제어된 운용 조건을 기반으로 추가적인 식별 절차(Identification Procedures)가 필요하다.

온라인 매개변수 식별(Online Parameter Identification)은 운용 중 불확실한 질량 특성을 조정하여 추정 정확도를 개선할 수 있다. 재귀 최소제곱법(Recursive Least Squares)과 관련 적응형 추정 기법(Adaptive Estimation Methods)은 측정된 힘, 가속도, 관절 운동으로부터 선택된 매개변수를 식별할 수 있다. 그러나 신뢰성 높은 식별에는 충분한 가진(Sufficient Excitation)과 적절한 관측 가능성 조건(Observability Conditions)이 필요하다. 서로 상관관계가 높은 매개변수를 지나치게 많이 동시에 추정하면 불안정하거나 물리적으로 비현실적인 결과가 발생할 수 있다.

관측 가능성(Observability)은 질량중심 추정의 근본적인 한계이다. 어떤 물리량이 관측 가능하다는 것은 사용 가능한 측정값과 시스템 동역학에 그 값을 다른 가능한 값들과 구별할 수 있을 만큼 충분한 정보가 포함되어 있다는 의미이다. 수평 지지면에서 측정한 정적 수직 힘(Static Vertical Force Measurements)은 주로 수평 질량중심 위치와 전체 무게를 제한한다. 수직 질량중심 위치를 추정하려면 일반적으로 서로 다른 방향에서의 측정이나 제어된 동적 가진(Controlled Dynamic Excitation)과 같은 추가 정보가 필요하다.

센서 보정(Sensor Calibration)은 추정 품질에 큰 영향을 미친다. IMU 바이어스(IMU Bias), 엔코더 오프셋(Encoder Offsets), 힘 센서 드리프트(Force Sensor Drift), 구동기 토크 불확실성(Actuator Torque Uncertainty)은 필터링만으로 제거할 수 없는 체계적인 오류(Systematic Errors)를 발생시킬 수 있다. 보정 절차에서는 센서 좌표계(Sensor Coordinate Frames), 스케일 계수(Scale Factors), 오프셋(Offsets), 측정 불확실성을 설정해야 한다. 온도 변화(Temperature Variation)와 기계적 마모(Mechanical Wear)는 특히 열악한 산업 환경에서 지속적으로 운용되는 로봇에 주기적인 재보정(Periodic Recalibration)을 요구할 수 있다.

질량중심 추정은 통신 지연(Communication Latency)과 센서 동기화(Sensor Synchronization)도 고려해야 한다. 관절 엔코더, IMU, 힘 센서, 외부 위치추정 시스템(External Localization Systems)은 서로 다른 샘플링 주파수(Sampling Frequencies)로 작동할 수 있다. 서로 다른 물리적 시점을 나타내는 측정값은 빠른 운동 중 겉보기 불일치(Apparent Inconsistencies)를 발생시킬 수 있다. 따라서 정확한 타임스탬프(Timestamps), 보간(Interpolation), 시간 정렬 상태 전파(Time-Aligned State Propagation)는 로봇의 순간 질량중심 상태에 대한 일관된 추정값을 유지하는 데 중요하다.

추정된 질량중심은 응용 목적에 따라 몸체 고정 좌표계(Body-Fixed Coordinate Frame), 세계 고정 좌표계(World-Fixed Coordinate Frame), 지형 정렬 좌표계(Terrain-Aligned Coordinate Frame)에서 표현할 수 있다. 몸체 좌표계 추정값은 탑재하중 변화나 관절 운동으로 인한 질량 재분포를 감지하는 데 유용하다. 세계 좌표계 추정값은 궤적 추종(Trajectory Tracking)과 동적 제어(Dynamic Control)를 지원한다. 지형 정렬 표현은 경사면이나 불규칙한 표면에서 접촉 형상과 중력 하중에 대한 질량중심 위치를 해석하는 데 도움이 된다.

추정 불확실성(Estimation Uncertainty)은 단일 수치 위치 뒤에 숨기지 않고 명시적으로 표현해야 한다. 공분산 행렬(Covariance Matrices) 또는 경계가 정의된 불확실성 영역(Bounded Uncertainty Regions)은 질량중심 좌표와 관련 상태에 대한 신뢰도를 설명할 수 있다. 접촉 전환(Contact Transitions), 센서 성능 저하(Sensor Degradation), 관측이 충분하지 않은 기동(Poorly Observed Maneuvers) 중에는 불확실성이 증가할 수 있다. 균형 제어기(Balance Controller)는 이러한 정보를 이용하여 안정성 여유(Stability Margins)를 확대하고 명령 가속도(Commanded Acceleration)를 줄이거나 더 보수적인 발 배치(Foot Placements)를 선택할 수 있다.

검증(Validation)에는 제어된 조건에서 추정된 질량중심 위치를 독립적인 기준 측정값(Independent Reference Measurements)과 비교하는 과정이 필요하다. 정적 중량 측정 지그(Static Weighing Fixtures), 보정된 지지 플랫폼(Calibrated Support Platforms), 정확하게 특성이 규명된 탑재하중 구성(Characterized Payload Configurations)은 유용한 기준을 제공할 수 있다. 시험에는 대칭 기립(Symmetric Standing), 비대칭 자세(Asymmetric Postures), 몸체 기울기(Body Inclination), 대표적인 탑재하중 변화가 포함되어야 한다. 동적 검증(Dynamic Validation)에는 기준 불확실성이 정량화된 정밀한 시간 동기화 운동 및 힘 측정값이 추가로 필요하다.

추정 성능(Estimation Performance)은 위치 오차(Position Error), 반복성(Repeatability), 수렴 시간(Convergence Time), 계산 지연(Computational Latency), 센서 교란에 대한 강건성(Robustness to Sensor Disturbances)을 통해 평가할 수 있다. 이러한 지표는 하나의 공칭 자세(Nominal Posture)가 아니라 의도된 전체 운용 범위(Operating Envelope)에서 검토해야 한다. 특히 다리 들어 올리기(Leg Lifting), 접촉 전환(Contact Transitions), 급가속(Rapid Acceleration), 경사면 운용(Inclined Surface Operation)에서는 모델 오류와 측정 불확실성의 영향이 커질 수 있으므로 주의가 필요하다.

실시간 사족보행 제어(Real-Time Quadruped Control)에서는 질량중심 추정이 계산 효율성(Computational Efficiency)과 물리적 정확성(Physical Accuracy) 사이의 균형을 유지해야 한다. 고주파 제어기(High-Frequency Controllers)는 관절 엔코더로 갱신되는 모델 기반 질량중심 계산(Model-Based CoM Calculations)을 사용할 수 있으며, 상대적으로 느린 추정 과정은 질량 매개변수나 탑재하중 특성을 정교하게 보정할 수 있다. 빠른 상태 전파(Fast State Propagation)와 느린 매개변수 적응(Slower Parameter Adaptation)을 분리하면 계산 부담을 줄일 수 있다. 시스템 아키텍처는 추정 상태, 기계 모델, 제어 명령 사이의 일관성을 유지해야 한다.

신뢰성 높은 질량중심 추정은 궁극적으로 기계적 지식(Mechanical Knowledge), 기구학적 측정(Kinematic Measurements), 관성 센싱(Inertial Sensing), 접촉 정보(Contact Information), 체계적인 검증(Systematic Validation)을 통합하는 데 달려 있다. 어떤 단일 센서도 모든 운용 조건에서 로봇의 질량 분포를 완전히 결정할 수 없다. 상호 보완적인 정보를 결합하고 관측 가능성의 한계를 인식함으로써 엔지니어는 질량중심 위치와 운동에 대한 유용한 추정값을 유지할 수 있으며, 이를 통해 안정적이고 신뢰할 수 있는 산업용 사족보행 로봇(Industrial Quadruped Robot)의 운용을 지원할 수 있다.

## 05.04 Static Stability

![](images/image4.png){width="7.268055555555556in" height="7.268055555555556in"}

정적 안정성(Static Stability)은 사족보행 로봇(Quadruped Robot)이 상당한 관성 효과(Inertial Effects)나 지속적인 동적 복구(Dynamic Recovery)에 의존하지 않고 기계적 평형(Mechanical Equilibrium)을 유지할 수 있는 능력을 의미한다. 이는 기립(Standing), 저속 보행(Slow Walking), 검사 위치 설정(Inspection Positioning), 제어된 조작(Controlled Manipulation)을 위한 기본 요구사항이다. 정적 안정성 분석(Static Stability Analysis)은 중력 하중(Gravitational Loading), 지면 접촉 형상(Ground Contact Geometry), 로봇의 질량중심(Center of Mass, CoM) 사이의 관계를 검토하여 특정 자세를 안전하게 유지할 수 있는지 판단한다.

정적 평형(Static Equilibrium)의 기본 조건은 모든 외력(External Forces)의 합과 모든 외부 모멘트(External Moments)의 합이 각각 0이 되는 것이다. 정지 상태의 사족보행 로봇에서는 중력이 질량중심을 통해 작용하고, 지면반력(Ground Reaction Forces)은 지지하는 발을 통해 작용한다. 이러한 힘들은 병진운동(Translational Motion)과 회전운동(Rotational Motion)에 대한 영향을 모두 균형 있게 상쇄해야 한다. 관절 토크(Joint Torques)는 필요한 기계적 구성을 유지하지만, 충분한 외부 접촉 지지(External Contact Support)를 독립적으로 대체할 수는 없다.

지지다각형(Support Polygon)은 사족보행 로봇의 정적 안정성 분석에서 핵심적인 개념이다. 지지다각형은 지형이 대체로 평면이고 발 접촉이 점접촉(Point Contact)에 가깝다고 가정할 때, 유효한 지면 접촉점(Effective Ground Contact Points)의 볼록껍질(Convex Hull)로 정의된다. 네 발로 서 있는 동안 지지다각형은 일반적으로 사각형(Quadrilateral)을 형성한다. 한 발을 들어 올리면 나머지 세 접촉점이 삼각형(Triangle)을 형성하므로 안정적인 질량중심 배치에 사용할 수 있는 영역이 감소한다.

평탄한 지면에서 중력만 작용하는 경우, 정적 평형을 위한 필수적인 기하학적 조건(Geometric Condition)은 질량중심의 수직 투영점(Vertical Projection)이 지지다각형 내부에 위치하는 것이다. 투영점이 이 영역 밖으로 이동하면 이상적인 접촉 가정(Ideal Contact Assumptions)하에서 음수가 아닌 수직 접촉력(Nonnegative Vertical Contact Forces)으로 중력 모멘트(Gravitational Moment)를 상쇄할 수 없다. 그러나 투영점이 다각형 내부에 있더라도 마찰 한계(Friction Limits), 구동기 제약조건(Actuator Constraints), 구조적 한계(Structural Limitations)를 위반하면 안정성이 보장되지 않는다.

정적 안정성 여유(Static Stability Margin)는 질량중심 투영점에서 가장 가까운 지지다각형 경계까지의 거리를 나타낸다. 안정성 여유가 클수록 일반적으로 작은 자세 변화(Posture Changes), 모델링 오차(Modeling Errors), 외부 교란(External Disturbances)에 대한 허용 범위가 커진다. 안정성 여유는 투영된 질량중심에서 다각형의 각 변까지의 최소 수직 거리(Minimum Perpendicular Distance)로 계산할 수 있다. 이를 해석할 때는 잠재적인 전도 방향(Potential Tipping Direction)과 지지 접촉의 기하학적 형상을 고려해야 한다.

수평면에서 대칭적으로 서 있는 사족보행 로봇은 질량중심 투영점이 지지다각형 내부의 중앙 부근에 위치하는 것이 바람직하다. 이러한 배치는 일반적으로 잠재적인 전도 경계(Tipping Boundaries)로부터 균형 잡힌 기하학적 여유(Geometric Clearance)를 제공한다. 그러나 다각형의 각 변까지의 거리가 동일하다고 해서 반드시 각 발에 동일한 하중이 작용하는 것은 아니다. 실제 반력(Reaction Forces)은 접촉 형상(Contact Geometry), 구조적 컴플라이언스(Structural Compliance), 관절 구성(Joint Configuration), 힘 분배(Force Distribution)에 따라 달라진다.

세 발 지지(Three-Legged Support)는 저속 보행과 의도적인 발 배치(Deliberate Foot Placement)에서 특히 중요하다. 다리를 들어 올리기 전에 로봇은 양의 안정성 여유(Positive Stability Margin)를 유지하기 위해 몸체를 나머지 세 발이 형성하는 지지 삼각형(Support Triangle) 쪽으로 이동시킬 수 있다. 이러한 질량 이동은 관절 운동과 사용 가능한 구동기 토크(Available Actuator Torque)에 맞춰 조정되어야 한다. 과도한 몸체 변위(Body Displacement)는 기하학적 안정성 조건을 만족하더라도 다리 작업공간(Leg Workspace)을 줄이고 관절 하중(Joint Loading)을 증가시키거나 불리한 기계적 구성을 만들 수 있다.

두 발만 지면과 접촉하는 경우 정적 안정성은 더욱 제한된다. 이상적인 점접촉 가정(Ideal Point-Contact Assumptions)에서 지지 영역은 선분(Line Segment)으로 축소되며, 중력 평형을 위해서는 질량중심 투영점이 해당 선분 위에 위치해야 한다. 이러한 구성에서는 사실상 2차원 기하학적 안정성 여유(Two-Dimensional Geometric Stability Margin)가 존재하지 않는다. 실제 두 발 지지 상태에서는 일반적으로 동적 제어(Dynamic Control), 추가적인 접촉 모멘트(Contact Moments), 또는 다른 안정화 메커니즘(Stabilizing Mechanisms)이 필요하다.

질량중심의 높이(CoM Height)는 로봇이 전도 교란(Tipping Disturbances)에 얼마나 민감하게 반응하는지에 영향을 미친다. 질량중심이 높을수록 일반적으로 고정된 지지 경계(Support Edge)를 중심으로 몸체가 동일한 각도로 기울어졌을 때 수직 투영점의 수평 변위(Horizontal Displacement)가 더 커진다. 또한 수평 외력(Horizontal External Forces)에 의해 발생하는 모멘트도 증가할 수 있다. 질량중심을 낮추면 교란 허용 능력(Disturbance Tolerance)이 향상될 수 있지만, 지상고(Ground Clearance), 다리 작업공간, 검사 요구사항(Inspection Requirements)이 가능한 배치를 제한한다.

경사진 지형(Inclined Terrain)에서는 질량중심을 지면에 수직으로 투영한다고 가정하는 대신 중력 방향(Direction of Gravity)을 기준으로 정적 안정성을 평가해야 한다. 채택된 접촉 모델(Contact Model)에서 중력 작용선(Gravitational Line of Action)은 실현 가능한 지지 영역(Feasible Support Region)과 교차해야 한다. 경사각(Slope Angle)이 증가하면 이 교차점은 일반적으로 내리막 방향의 경계(Downhill Boundary) 쪽으로 이동한다. 따라서 자세나 발 배치를 조정하지 않으면 사용 가능한 안정성 여유가 감소한다.

지면 마찰(Ground Friction)은 지지다각형의 기하학적 조건을 넘어서는 추가 제약조건을 도입한다. 미끄러짐(Sliding)을 방지하려면 접촉력이 지지 표면의 마찰 한계(Friction Limits) 내에 있어야 한다. 로봇이 기하학적 전도 조건(Geometric Tipping Condition)을 만족하더라도 필요한 접선방향 힘(Tangential Forces)이 사용 가능한 마찰력을 초과하면 평형을 잃을 수 있다. 따라서 정적 안정성 분석에서는 전도 저항(Tipping Resistance), 미끄럼 저항(Sliding Resistance), 전체 접촉력 분포의 실현 가능성(Contact-Force Distribution Feasibility)을 구분해야 한다.

불규칙한 지형(Uneven Terrain)은 발 접촉점이 서로 다른 높이와 방향에 위치할 수 있으므로 정적 안정성 분석을 복잡하게 만든다. 단순한 수평 지지다각형(Horizontal Support Polygon)은 초기 기하학적 평가에 유용하지만, 사용 가능한 접촉 렌치(Contact Wrenches)를 완전히 표현하지 못할 수 있다. 보다 일반적인 분석에서는 3차원 접촉 위치(Three-Dimensional Contact Positions), 국부 표면 법선(Local Surface Normals), 마찰원뿔(Friction Cones), 허용 접촉 모멘트(Permissible Contact Moments)를 고려한다. 이러한 요소들은 물리적으로 실현 가능한 접촉력으로 중력을 상쇄할 수 있는지를 결정한다.

압력중심(Center of Pressure, CoP)은 정적 지지 하중(Static Support Loading)을 표현하는 또 다른 유용한 개념이다. 접촉점들이 대체로 동일 평면에 위치하는 경우, 압력중심은 합성 수직 지면반력(Resultant Normal Ground Reaction Force)이 작용하는 유효 위치를 나타낸다. 평탄한 지면에서 중력만이 외부 하중으로 작용하는 이상적인 정적 평형 상태에서는 압력중심이 질량중심의 수직 투영점과 일치한다. 추가적인 외력, 접촉 모멘트 또는 경사진 지지 조건에서는 보다 신중한 해석이 필요하다.

정적 안정성은 구동기 성능(Actuator Capability)에도 영향을 받는다. 접촉 형상이 평형을 허용하더라도 필요한 관절 토크가 구동기의 연속 정격(Continuous Actuator Ratings)이나 동력전달장치 한계(Transmission Limits)를 초과할 수 있다. 관절 토크 요구량(Joint Torque Demands)은 자세, 링크 형상(Link Geometry), 중력, 접촉력 분포에 의해 결정된다. 따라서 실현 가능한 정적 구성(Feasible Static Configuration)은 구동기의 과열(Overheating)이나 과부하(Overloading) 없이 외부 힘의 평형과 내부 기계적 제약조건을 모두 만족해야 한다.

탑재하중 배치(Payload Placement)는 산업용 검사 사족보행 로봇(Industrial Inspection Quadrupeds)의 정적 안정성 특성을 크게 변화시킬 수 있다. 높은 위치에 장착된 카메라(Elevated Cameras), 회전형 라이다 장치(Rotating LiDAR Assemblies), 검사용 로봇팔(Inspection Manipulators), 교체형 센서 모듈(Interchangeable Sensor Modules)은 전체 질량중심 위치를 변화시킨다. 전방에 장착된 장비는 전방 지지 경계(Front Support Boundary) 근처의 안정성 여유를 감소시킬 수 있으며, 비대칭 탑재하중(Asymmetric Payloads)은 횡방향 불균형(Lateral Imbalance)을 유발할 수 있다. 탑재하중 구성이 변경될 때마다 안정성 계산을 갱신해야 한다.

저속 검사 기동(Slow Inspection Maneuvers)에서는 로봇이 비표준 자세(Nonstandard Postures)를 장시간 유지해야 하는 경우가 많다. 예를 들어 장비 아래로 몸통을 낮추거나, 검사 대상(Inspection Target) 쪽으로 몸체를 기울이거나, 높은 구조물 근처에 센서를 배치하는 작업이 있다. 이러한 구성은 질량중심을 이동시키고 관절 하중을 재분배할 수 있다. 정적 안정성 평가에서는 기하학적 지지 여유(Geometric Support Margin)와 각 검사 자세에 필요한 지속 토크(Sustained Torque Requirements)를 모두 고려해야 한다.

실제 안정성 여유(Practical Stability Margins)를 평가할 때는 외부 교란(External Disturbances)을 포함해야 한다. 케이블 장력(Cable Tension), 검사 표면과의 접촉(Contact with Inspection Surfaces), 풍하중(Wind Loading), 작은 우발적 충격(Accidental Pushes)은 추가적인 힘과 모멘트를 발생시킬 수 있다. 이러한 하중은 평형 조건을 변화시키고 유효 전도 여유(Effective Tipping Margin)를 감소시킬 수 있다. 따라서 공학적 평가에서는 지지다각형 여유를 보편적인 강건성 지표(Universal Robustness Measure)로 취급하기보다 대표적인 교란 방향과 크기를 명시해야 한다.

정적 안정성은 질량중심 투영점이 지지다각형 내부의 선택된 영역에 머물도록 제한함으로써 자세 최적화(Posture Optimization)에 통합할 수 있다. 추가 제약조건은 관절 토크(Joint Torque), 발 하중(Foot Loading), 기구학적 도달 범위(Kinematic Reach)를 제한할 수 있다. 최적화 목적(Optimization Objective)은 안정성 여유 향상, 구동기 부담 감소, 검사 접근성(Inspection Accessibility) 개선 등이 될 수 있다. 이러한 정식화(Formulations)는 실제 물리적 운동을 명령하기 전에 기계적으로 실현 가능한 구성을 식별하는 데 도움이 된다.

허용 가능한 안정성 여유(Acceptable Stability Margins)를 설정할 때는 모델 불확실성(Model Uncertainty)을 고려해야 한다. 질량 특성(Mass Properties), 관절 보정(Joint Calibration), 지형 형상(Terrain Geometry), 접촉 감지(Contact Detection)의 오류는 실제 질량중심 투영점을 예측 위치에서 벗어나게 할 수 있다. 보수적인 제어기(Conservative Controller)는 이론적 한계(Theoretical Limit)에서 직접 작동하도록 허용하는 대신 지지 경계로부터 최소 이격거리(Minimum Clearance)를 요구할 수 있다. 필요한 이격거리는 검증된 불확실성과 운용 위험(Operational Risk)을 반영해야 한다.

정적 안정성 검증(Static Stability Validation)은 평탄한 지면에서 수행하는 제어된 기립 시험(Controlled Standing Tests)으로 시작할 수 있다. 로봇을 대표적인 구성(Representative Configurations)에 배치하고 관절 토크, 몸체 방향(Body Orientation), 발 접촉력(Foot Contact Forces), 질량중심 추정값(CoM Estimates)을 기록한다. 이후 시험에서는 비대칭 자세(Asymmetric Postures), 축소된 지지 영역(Reduced Support Regions), 제어된 경사 조건(Controlled Inclinations)을 도입할 수 있다. 시험 절차에는 안정성 한계에 접근할 때 손상을 방지하기 위한 보호 장비(Protective Equipment)와 안전한 복구 방법(Safe Recovery Methods)이 포함되어야 한다.

성능 지표(Performance Metrics)에는 최소 안정성 여유(Minimum Stability Margin), 최대 유지 가능 경사각(Maximum Sustainable Inclination), 허용 탑재하중 편차(Allowable Payload Offset), 관절 토크 사용률(Joint Torque Utilization), 지정된 외부 교란에 대한 저항성(Resistance to Specified External Disturbances)이 포함될 수 있다. 어떤 단일 지표도 모든 고장 메커니즘(Failure Mechanisms)을 포괄하지 못하므로 이러한 측정값은 함께 해석해야 한다. 서로 다른 자세와 탑재하중 구성에서 반복 가능한 시험(Repeatable Testing)을 수행하면 의도된 운용 조건에 대한 실용적인 정적 안정성 범위(Static Stability Envelope)를 설정하는 데 도움이 된다.

정적 안정성은 많은 임무에서 고속 이동(High-Speed Locomotion)보다 정밀한 위치 설정(Precise Positioning)과 신뢰성 높은 정지 운용(Reliable Stationary Operation)을 우선시하는 산업용 검사 로봇(Industrial Inspection Robots)에 특히 중요하다. 로봇은 열화상 영상(Thermal Images), 음향 측정값(Acoustic Measurements), 고해상도 공간 데이터(High-Resolution Spatial Data)를 수집하는 동안 움직이지 않고 정지 상태를 유지해야 할 수 있다. 충분한 지지 여유(Support Margins)와 실현 가능한 관절 하중(Feasible Joint Loads)을 유지하면 의도하지 않은 몸체 움직임을 줄이고 검사 측정의 반복성(Repeatability)을 향상시킬 수 있다.

완전한 정적 안정성 평가(Complete Static Stability Assessment)는 질량중심 위치(CoM Location), 접촉 형상(Contact Geometry), 중력 하중(Gravitational Loading), 마찰 한계(Friction Limits), 구동기 성능(Actuator Capability), 외부 교란(External Disturbances)을 통합한다. 지지다각형은 직관적인 출발점을 제공하지만, 실제로 특정 구성을 유지할 수 있는지는 물리적으로 실현 가능한 힘과 모멘트의 평형(Force and Moment Equilibrium)에 의해 결정된다. 이러한 원리는 사족보행 로봇의 동적 안정성 분석(Dynamic Stability Analysis), 질량중심 궤적 계획(CoM Trajectory Planning), 강건한 균형 제어(Robust Balance Control)를 위한 기초를 형성한다.

## 05.05 Dynamic Stability

![](images/image5.png){width="7.268055555555556in" height="7.268055555555556in"}

동적 안정성(Dynamic Stability)은 사족보행 로봇(Quadruped Robot)이 가속도(Acceleration), 변화하는 지면 접촉(Changing Ground Contacts), 외부 교란(External Disturbances)을 경험하는 동안 제어된 운동(Controlled Motion)을 유지하거나 복구할 수 있는 능력을 의미한다. 정적 안정성(Static Stability)과 달리 동적 안정성은 운동량의 변화(Momentum Evolution)와 접촉력의 협조적 적용(Coordinated Application of Contact Forces)에 의존한다. 이는 걷기(Walking), 트로팅(Trotting), 달리기(Running), 회전(Turning), 장애물 통과(Obstacle Negotiation), 불규칙한 산업 환경에서의 신뢰성 높은 이동에 필수적이다.

동적 안정성의 기본 원리는 로봇이 물리적으로 실현 가능한 외력(External Forces)과 모멘트(Moments)를 통해 병진운동(Translational Motion)과 회전운동(Rotational Motion)을 조절해야 한다는 것이다. 지면반력(Ground Reaction Forces)은 몸체 가속도(Body Acceleration)를 제어하는 주요 수단이며, 중력(Gravity)은 운동에 지속적으로 영향을 미친다. 안정적인 거동을 위해서는 접촉 제약조건(Contact Constraints), 마찰 제약조건(Friction Constraints), 구동기 제약조건(Actuator Constraints)을 위반하지 않으면서 선운동량(Linear Momentum)과 각운동량(Angular Momentum)을 적절하게 변화시켜야 한다.

질량중심(Center of Mass, CoM)은 동적 균형(Dynamic Balance)을 분석하기 위한 핵심 기준을 제공한다. 뉴턴의 제2법칙(Newton\'s Second Law)에 따르면 전체 외력(Total External Force)은 로봇의 질량과 질량중심 가속도(CoM Acceleration)의 곱과 같다. 따라서 동적 안정성은 질량중심의 순간적인 위치(Instantaneous Position)만으로 평가할 수 없다. 균형을 예측하려면 질량중심의 속도(Velocity), 가속도(Acceleration), 미래 궤적(Future Trajectory), 사용 가능한 지면 접촉과의 관계도 고려해야 한다.

각운동량(Angular Momentum)도 사족보행 로봇이 이동 중 피치(Pitch), 롤(Roll), 요(Yaw) 운동을 경험하기 때문에 매우 중요하다. 질량중심을 기준으로 작용하는 외부 모멘트(External Moments)는 전체 각운동량의 변화율(Rate of Change of Angular Momentum)을 결정한다. 이러한 모멘트는 주로 질량중심에서 떨어진 위치에 작용하는 지면반력으로부터 발생한다. 협조적인 힘 분배(Coordinated Force Distribution)를 통해 제어기는 병진운동을 제어하는 동시에 몸체 회전(Body Rotation)을 조절할 수 있다.

동적 균형은 질량중심 투영점(CoM Projection)이 순간적인 지지다각형(Instantaneous Support Polygon) 밖으로 일시적으로 이동하더라도 즉각적인 실패가 발생하지 않을 수 있다는 점에서 정적 평형(Static Equilibrium)과 근본적으로 다르다. 운동량(Momentum)과 적절한 시점에 이루어지는 미래 접촉(Future Contacts)을 통해 로봇은 균형을 회복할 수 있다. 그러나 이러한 거동은 남아 있는 운동 상태, 접촉 가능성(Contact Opportunities), 구동기 성능(Actuator Capabilities)이 회복 불가능한 구성(Unrecoverable Configuration)에 도달하기 전에 균형 회복을 허용하는 경우에만 실현 가능하다.

지지다각형(Support Polygon)은 동적 보행(Dynamic Locomotion) 중에도 유용하지만, 접촉 조건이 변화함에 따라 그 해석도 달라진다. 걷기(Walking)에서는 세 개 또는 네 개의 발이 지지할 수 있지만, 트로팅(Trotting)은 대각선 발 쌍(Diagonal Foot Pairs)에 의존하는 경우가 많다. 달리기(Running)에는 지면 접촉이 전혀 없는 짧은 비행 구간(Flight Phases)이 포함될 수 있다. 따라서 동적 안정성 분석에서는 전체 운동 과정에서 고정된 기하학적 지지 영역을 가정하는 대신 시간에 따라 변화하는 접촉 집합(Time-Varying Contact Sets)을 고려해야 한다.

영모멘트점(Zero Moment Point, ZMP)은 적절한 접촉 가정(Contact Assumptions)하에서 동적 균형을 분석하는 데 널리 사용되는 개념이다. 이는 선택된 지지 평면(Support Plane)에서 합성 접촉 모멘트(Resultant Contact Moment)의 수평 성분이 0이 되는 지점을 의미한다. ZMP를 실현 가능한 지지 영역(Feasible Support Region) 내부에 유지하는 것은 유용한 균형 기준(Balance Criterion)이 될 수 있다. 그러나 비행 구간, 강한 비동일평면 접촉(Noncoplanar Contacts), 상당한 접촉 전환(Contact Transitions) 중에는 기존 ZMP 해석이 복잡해진다.

선형 역진자 모델(Linear Inverted Pendulum Model, LIPM)은 로봇을 지면 위에서 지지되는 집중 질량(Concentrated Mass)으로 표현하여 동적 균형을 단순화한다. 질량중심 높이(CoM Height)가 거의 일정하고 중심 각운동량(Centroidal Angular Momentum)의 변화가 무시할 수 있을 정도로 작다는 가정하에서 수평 질량중심 가속도(Horizontal CoM Acceleration)는 질량중심과 ZMP 사이의 변위(Displacement)에 연결된다. 이러한 축소차수 모델(Reduced-Order Model)은 효율적인 균형 예측을 지원하지만, 그 가정은 공격적인 사족보행 운동(Aggressive Quadruped Motion)에서 정확도를 제한한다.

포획점(Capture Point) 개념은 동적 균형 회복(Dynamic Balance Recovery)을 이해하기 위한 또 다른 방법을 제공한다. 이는 특정 가정하에서 적절한 미래 접촉(Future Contact)을 통해 단순화된 시스템을 이론적으로 정지 상태에 가깝게 만들 수 있는 위치를 나타낸다. 포획점은 질량중심 위치와 속도 모두에 의존하므로 정적인 위치 정보만 사용하는 것보다 더 많은 정보를 제공한다. 사족보행 로봇에서는 포획점 기반 판단(Capture-Based Reasoning)이 외부 교란과 보행 전환(Gait Transitions) 중 발 배치(Foot Placement)를 결정하는 데 도움이 될 수 있다.

중심동역학(Centroidal Dynamics)은 사족보행 로봇의 동적 안정성을 분석하기 위한 보다 일반적인 프레임워크를 제공한다. 중심동역학은 외부 접촉력(External Contact Forces)과 모멘트를 이용하여 시스템 질량중심을 기준으로 전체 선운동량과 각운동량이 어떻게 변화하는지 설명한다. 단순화된 진자 모델(Pendulum Models)과 달리 중심동역학 공식화(Centroidal Formulations)는 변화하는 질량중심 높이와 상당한 각운동량을 표현할 수 있다. 그러나 정확도는 현실적인 접촉 모델(Contact Models), 질량 특성(Mass Properties), 동역학적으로 실현 가능한 전신 운동(Whole-Body Motion)에 의존한다.

지면반력 분배(Ground Reaction Force Distribution)는 동적 안정화(Dynamic Stabilization)의 주요 제어 변수이다. 각 지지 발(Supporting Foot)은 단방향 접촉 제약조건(Unilateral Contact Constraints)과 마찰 제약조건을 만족하는 힘을 제공해야 한다. 제어기는 이러한 힘을 조절하여 질량중심을 가속하고 몸체 회전을 억제하며 접지력(Traction)을 유지할 수 있다. 수학적으로 바람직한 접촉력이 실제로 구현되지 않을 수 있으므로 힘 최적화(Force Optimization)는 관절 토크 한계(Joint Torque Limits)와 실현 가능한 다리 구성(Feasible Leg Configurations)도 준수해야 한다.

마찰 한계(Friction Limitations)는 급가속(Rapid Acceleration), 제동(Braking), 회전(Turning) 중 특히 중요해진다. 각 접촉력의 접선방향 성분(Tangential Component)은 해당 표면의 마찰 용량(Friction Capacity) 이내에 있어야 한다. 명령된 힘이 이러한 한계를 초과하면 발 미끄러짐(Foot Slipping)이 발생하여 가정된 접촉 동역학(Contact Dynamics)이 더 이상 유효하지 않을 수 있다. 따라서 강건한 안정화(Robust Stabilization)를 위해서는 현실적인 마찰 추정(Friction Estimates), 접촉 모니터링(Contact Monitoring), 접지 조건 변화에 따른 보정 제어(Corrective Control)가 필요하다.

보행 유형 선택(Gait Selection)은 사족보행 로봇의 동적 안정성 요구사항에 큰 영향을 미친다. 저속 걷기(Slow Walking)는 상대적으로 넓은 지지 영역과 작은 관성력을 유지할 수 있지만, 트로팅은 대각선 지지(Diagonal Support)의 협조와 더욱 적극적인 운동량 조절(Momentum Regulation)을 요구한다. 빠른 달리기(Faster Running)는 더 큰 충격력(Impact Forces)과 비행 구간(Aerial Phases)을 발생시킨다. 따라서 각 보행 유형은 질량중심 궤적 계획(CoM Trajectory Planning), 접촉 시점(Contact Timing), 교란 억제(Disturbance Rejection)에 서로 다른 요구사항을 부여한다.

몸체 자세(Body Posture)는 질량중심 위치, 회전관성(Rotational Inertia), 사용 가능한 다리 작업공간(Leg Workspace)을 변화시켜 동적 안정성에 기여한다. 몸통을 낮추면 특정 전도 경향(Tipping Tendencies)을 줄일 수 있으며, 다리를 확장하면 도달 범위(Reach)가 증가하고 접촉 형상(Contact Geometry)이 변화할 수 있다. 그러나 급격한 자세 변화(Aggressive Posture Changes)는 관절 토크 요구량(Joint Torque Demands)을 증가시키거나 기계적 여유 공간(Mechanical Clearance)을 감소시킬 수 있다. 안정적인 보행에는 몸체 방향(Body Orientation), 질량중심 운동(CoM Motion), 발 배치의 협조적 최적화(Coordinated Optimization)가 필요하다.

모델 예측 제어(Model Predictive Control, MPC)는 유한 예측 구간(Finite Prediction Horizon)에서 동적 균형을 조정하는 데 일반적으로 사용된다. MPC는 목표 속도(Desired Velocity), 보행 시점(Gait Timing), 물리적 제약조건(Physical Constraints)을 고려하면서 미래 질량중심 운동과 접촉력 요구사항을 예측한다. 제어기는 추정된 로봇 상태(Estimated Robot States)를 이용하여 해를 반복적으로 갱신한다. 이러한 이동 구간 접근법(Receding-Horizon Approach)을 통해 계획된 운동은 외부 교란과 변화하는 지형 조건(Terrain Conditions)에 적응할 수 있다.

전신 제어(Whole-Body Control, WBC)는 목표 질량중심 거동(Desired CoM Behavior)과 접촉력을 협조된 관절 수준 명령(Joint-Level Commands)으로 변환한다. 전신 제어는 로봇의 다물체 동역학(Multibody Dynamics), 기구학적 제약조건(Kinematic Constraints), 구동기 성능, 접촉 조건을 고려한다. 관절형 구조(Articulated Structure) 전체에 제어 목표(Control Objectives)를 분배함으로써 적절한 발 상호작용(Foot Interactions)을 유지하면서 몸체 운동을 조절할 수 있다. 그 효과는 정확한 상태 추정(State Estimation)과 일관된 동역학 모델(Dynamic Models)에 의존한다.

상태 추정(State Estimation)은 동적 안정성이 항상 직접 측정할 수 없는 물리량에 의존하기 때문에 필수적이다. 관절 엔코더(Joint Encoders), 관성측정장치(Inertial Measurement Units, IMUs), 접촉 센서(Contact Sensors), 힘 추정값(Force Estimates)은 몸체 운동과 지지 조건에 관한 정보를 제공한다. 추정기(Estimators)는 이러한 측정값을 결합하여 질량중심 위치, 속도, 방향(Orientation), 접촉 상태(Contact States)를 재구성한다. 이러한 추정값의 오류는 특히 빠른 접촉 전환 중 잘못된 안정화 명령(Stabilization Commands)을 발생시킬 수 있다.

외부 교란(External Disturbances)은 동적 균형에 추가적인 어려움을 발생시킨다. 예상하지 못한 밀림(Unexpected Pushes), 지형 충격(Terrain Impacts), 발 미끄러짐(Foot Slipping), 갑작스러운 탑재하중 이동(Sudden Payload Movement)은 로봇의 운동량을 변화시키고 계획된 궤적(Planned Trajectories)을 무효화할 수 있다. 회복을 위해서는 지면반력의 신속한 재분배(Rapid Redistribution), 몸체 자세 조정(Body Posture Adjustment), 보정 발걸음(Corrective Stepping)이 필요할 수 있다. 적절한 대응은 교란 크기(Disturbance Magnitude), 남아 있는 접촉 능력(Remaining Contact Capability), 균형 회복이 불가능해지기 전까지의 가용 시간에 따라 달라진다.

불규칙한 지형(Uneven Terrain)에서의 동적 안정성은 3차원 접촉 형상(Three-Dimensional Contact Geometry)을 고려해야 한다. 발은 서로 다른 높이, 방향, 마찰 특성(Friction Properties)을 가진 표면과 접촉할 수 있다. 따라서 단순화된 평면 안정성 기준(Planar Stability Criteria)은 실현 가능한 운동(Feasible Motion)에 대한 불완전한 정보만 제공할 수 있다. 보다 일반적인 분석은 접촉 렌치(Contact Wrenches), 중심 운동량(Centroidal Momentum), 구동기 제약조건, 미래 발 디딤 위치의 가용성(Future Foothold Availability)을 평가하여 로봇이 제어된 보행을 유지할 수 있는지 판단한다.

산업용 검사 탑재장비(Industrial Inspection Payloads)는 질량중심을 이동시키고 관성텐서(Inertia Tensor)를 변화시켜 동적 안정성에 영향을 미칠 수 있다. 높은 위치의 센서(Elevated Sensors), 회전형 검사 장치(Rotating Inspection Devices), 관절형 계측 장비(Articulated Instruments)는 구성에 따라 달라지는 질량 재분포(Configuration-Dependent Mass Redistribution)를 발생시킬 수 있다. 이러한 영향은 가속, 회전, 급정지(Abrupt Stopping) 중 더욱 커진다. 동역학 모델과 제어기는 알려진 탑재하중 특성(Payload Properties)을 반영하고, 검사 장비를 교체하거나 재배치할 때 불확실성을 고려해야 한다.

동적 안정성 여유(Dynamic Stability Margins)는 운동과 미래 제어 가능성(Future Control Opportunities)에 의존하므로 정적 지지 여유(Static Support Margins)보다 정의하기 어렵다. 유용한 지표에는 실현 가능한 접촉력 여유(Contact-Force Reserves), 운동량 한계(Momentum Limits), 포획 영역(Capture Regions), 지정된 외부 교란으로부터 회복할 수 있는 능력이 포함된다. 의미 있는 안정성 평가는 허용 가능한 제어 동작(Control Actions)과 접촉의 연속적인 조합이 로봇의 의도된 운동을 유지하거나 복구할 수 있는지 고려해야 한다.

시뮬레이션(Simulation)은 실제 배치(Physical Deployment) 전에 동적 안정성을 평가하기 위한 중요한 환경을 제공한다. 다물체 시뮬레이션(Multibody Simulation)은 제어된 조건에서 보행 전환(Gait Transitions), 접촉 충격(Contact Impacts), 지형 변화(Terrain Variations), 외부 교란을 재현할 수 있다. 엔지니어는 질량중심 궤적(CoM Trajectories), 각운동량, 접촉력, 구동기 하중(Actuator Loading)을 검토할 수 있다. 이상화된 시뮬레이션(Idealized Simulations)은 실제 안정성을 과대평가할 수 있으므로 모델 불확실성(Model Uncertainty)과 접촉 매개변수 민감도(Contact Parameter Sensitivity)를 평가해야 한다.

실험적 검증(Experimental Validation)은 통제된 안전 조건(Controlled Safety Conditions)에서 동적 과제를 단계적으로 도입해야 한다. 초기 시험에서는 평탄한 지면에서 저속 보행(Low-Speed Walking), 가속(Acceleration), 감속(Deceleration), 회전(Turning)을 검토할 수 있다. 후속 평가에는 보행 전환, 경사면(Inclined Surfaces), 불규칙한 지형, 보정된 외부 교란(Calibrated Disturbances)이 포함될 수 있다. 기록된 측정값은 예측된 질량중심 운동, 접촉력, 회복 거동(Recovery Behavior)과 실제 관측 결과 사이의 정량적 비교(Quantitative Comparison)를 지원해야 한다.

동적 안정성 성능(Dynamic Stability Performance)은 추종 오차(Tracking Error), 교란 회복 시간(Disturbance Recovery Time), 허용 가속도(Allowable Acceleration), 미끄러짐 빈도(Slip Frequency), 접촉력 사용률(Contact-Force Utilization), 성공적인 보행 전환 비율(Successful Gait Transition Rates)을 통해 평가할 수 있다. 안정적인 거동에는 운동 정확도(Motion Accuracy)와 물리적 실현 가능성(Physical Feasibility)이 모두 포함되므로 이러한 지표는 함께 평가해야 한다. 대표적인 운용 조건에서 반복 가능한 시험(Repeatable Testing)을 수행하면 로봇의 실용적인 동적 안정성 범위(Dynamic Stability Envelope)를 설정하는 데 도움이 된다.

궁극적으로 동적 안정성은 질량중심 운동(CoM Motion), 중심 운동량(Centroidal Momentum), 지면 접촉 역학(Ground Contact Mechanics), 구동기 제약조건(Actuator Constraints), 상태 추정(State Estimation), 예측 제어(Predictive Control)를 통합된 보행 프레임워크(Unified Locomotion Framework)로 결합한다. 그 목적은 단순히 순간적인 전도(Instantaneous Tipping)를 방지하는 것이 아니라 제어된 운동을 수행하고 외부 교란으로부터 회복할 수 있는 능력을 유지하는 것이다. 이러한 원리는 산업용 검사 환경(Industrial Inspection Environments)에서 질량중심 궤적 계획(CoM Trajectory Planning), 질량중심 제어(CoM Control), 신뢰성 높은 사족보행 이동(Reliable Quadruped Mobility)을 위한 기초를 형성한다.

## 05.06 CoM Trajectory Planning

![](images/image6.png){width="7.268055555555556in" height="7.268055555555556in"}

질량중심 궤적 계획(Center of Mass Trajectory Planning, CoM Trajectory Planning)은 사족보행 로봇(Quadruped Robot)이 균형(Balance), 접촉 실현 가능성(Contact Feasibility), 목표 보행 성능(Desired Locomotion Performance)을 유지하면서 전체 질량을 공간상에서 어떻게 이동시킬지 결정하는 과정이다. 단순한 위치 계획(Position Planning)과 달리 속도(Velocity), 가속도(Acceleration), 지지 전환(Support Transitions), 물리적 제약조건(Physical Constraints)을 고려한다. 잘 설계된 질량중심 궤적은 몸체 운동(Body Movement)을 발 배치(Foot Placement) 및 지면반력(Ground Reaction Forces)과 조정하여 안정적인 보행, 회전, 장애물 통과를 가능하게 한다.

주요 목표는 계획된 운동 전체에서 안정성 요구사항(Stability Requirements)을 만족하는 연속적인 질량중심 운동 프로파일(Continuous CoM Motion Profile)을 생성하는 것이다. 이 프로파일은 시간의 함수로 위치, 속도, 가속도를 나타낸다. 계획기(Planner)는 목표 운동이 사용 가능한 접촉(Available Contacts), 구동기 성능(Actuator Capabilities), 로봇의 기계적 형상(Mechanical Geometry)과 양립할 수 있도록 해야 한다. 기하학적으로 유효해 보이는 궤적이라도 과도한 힘이나 토크 요구량 때문에 동역학적으로 실현 불가능(Dynamically Infeasible)할 수 있다.

질량중심 궤적 계획은 목표 보행 작업(Desired Locomotion Task)과 추정된 로봇 상태(Estimated Robot State)에서 시작한다. 입력에는 일반적으로 현재 질량중심 위치와 속도, 몸체 방향(Body Orientation), 명령된 이동 방향(Commanded Travel Direction), 지형 정보(Terrain Information), 예상 발 접촉(Anticipated Foot Contacts)이 포함된다. 계획기에는 로봇의 질량 특성(Mass Properties)과 운용 한계(Operational Limits)에 대한 표현도 필요하다. 이러한 입력은 물리적으로 의미 있는 운동 궤적을 생성하기 위한 초기 조건(Initial Conditions)과 제약조건을 설정한다.

질량중심 운동과 지면반력의 관계는 뉴턴의 제2법칙(Newton\'s Second Law)을 따른다. 외력의 합(Sum of External Forces)은 전체 로봇 질량과 질량중심 가속도의 곱과 같으며, 중력(Gravity)도 외력에 포함된다. 따라서 계획된 각각의 가속도는 그에 상응하는 접촉력 요구량(Contact-Force Requirement)을 의미한다. 실현 가능한 궤적(Feasible Trajectory)은 마찰 제약조건(Friction Constraints), 단방향 접촉 조건(Unilateral Contact Conditions), 사용 가능한 구동기 토크 한계(Actuator Torque Limits)를 만족하는 지면반력을 허용해야 한다.

정적 보행(Static Walking)은 로봇이 세 개 또는 네 개의 지지 발(Supporting Feet)을 이용하여 균형을 유지할 수 있으므로 비교적 단순한 궤적 계획 사례이다. 발을 들어 올리기 전에 계획기는 질량중심 투영점(CoM Projection)을 나머지 지지다각형(Support Polygon)의 내부로 이동시킬 수 있다. 이러한 운동은 이후 유각 단계(Swing Phase)에서 기하학적 안정성 여유(Geometric Stability Clearance)를 증가시킨다. 계획된 질량 이동은 불필요한 관성 하중(Inertial Loading)과 과도한 관절 토크(Joint Torque)를 방지할 수 있도록 충분히 부드러워야 한다.

동적 보행(Dynamic Gaits)은 지지 영역(Support Region)이 빠르게 변화하므로 더욱 정교한 질량중심 궤적 계획이 필요하다. 트로팅(Trotting)에서는 대각선 발 쌍(Diagonal Foot Pairs)이 간헐적인 지지를 제공하며, 더 빠른 보행에서는 비행 구간(Aerial Phases)이 포함될 수 있다. 질량중심 궤적은 운동량 변화(Momentum Evolution)를 예정된 접촉 이벤트(Scheduled Contact Events)와 조정해야 한다. 질량중심 투영점이 지속적으로 지지다각형 내부에 머물도록 요구하는 대신, 계획기는 미래의 힘과 접촉이 목표 운동을 유지할 수 있는지 평가한다.

선형 역진자 모델(Linear Inverted Pendulum Model, LIPM)은 단순화된 질량중심 계획에 자주 사용된다. 질량중심 높이(CoM Height)가 거의 일정하고 중심 각운동량(Centroidal Angular Momentum)의 변화가 무시할 수 있을 정도로 작다는 가정하에서 수평 질량중심 가속도(Horizontal CoM Acceleration)는 영모멘트점(Zero Moment Point, ZMP)과 연결될 수 있다. 이러한 관계는 계산 효율적인 궤적 생성(Computationally Efficient Trajectory Generation)을 가능하게 한다. 그러나 상당한 수직 운동(Vertical Motion), 급격한 회전(Aggressive Turning), 심하게 불규칙한 지형에서는 이러한 가정이 제약으로 작용한다.

ZMP 기반 계획(ZMP-Based Planning)은 선택된 모델 가정(Model Assumptions)하에서 실현 가능한 지지 영역(Feasible Support Region) 내부에 허용 가능한 ZMP 위치를 생성하는 질량중심 궤적을 찾는다. 이러한 접근법은 예측 가능한 접촉을 이용하는 제어된 보행(Controlled Walking)에 효과적일 수 있다. 그러나 ZMP 제약조건만으로는 전신 실현 가능성(Whole-Body Feasibility)이 보장되지 않는다. 궤적을 실제 실행에 사용하기 전에 관절 한계(Joint Limits), 접촉 마찰(Contact Friction), 구동기 토크(Actuator Torque), 회전 동역학(Rotational Dynamics)도 평가해야 한다.

포획점 계획(Capture-Point Planning)은 미래 지지 위치(Future Support Placement)를 결정할 때 질량중심 속도를 반영한다. 현재 질량중심 투영점이 지지 영역 내부에 있더라도 지지 경계(Support Boundary)를 향해 빠르게 이동하는 로봇에는 보정 발 디딤 위치(Corrective Foothold)가 필요할 수 있다. 포획 기반 방법(Capture-Based Methods)은 적절한 미래 접촉이 원하지 않는 운동을 정지시키는 데 도움이 될 수 있는 위치를 추정한다. 이러한 개념은 교란 복구(Disturbance Recovery), 보행 전환(Gait Transitions), 적응형 발걸음(Adaptive Stepping)에 특히 유용하다.

중심 궤적 계획(Centroidal Trajectory Planning)은 선운동량(Linear Momentum)과 각운동량(Angular Momentum)을 모두 고려하여 축소차수 접근법(Reduced-Order Approaches)을 확장한다. 계획기는 목표 운동량 변화(Desired Momentum Evolution) 및 접촉력 분배(Contact-Force Distribution)와 함께 질량중심 운동을 결정한다. 이러한 공식화(Formulation)는 일정 높이 진자 모델(Constant-Height Pendulum Models)보다 변화하는 몸체 높이와 상당한 회전운동(Rotational Motion)을 효과적으로 표현할 수 있다. 실제 정확도는 신뢰성 높은 질량 특성, 접촉 예측(Contact Predictions), 실현 가능한 전신 구성(Whole-Body Configurations)에 의존한다.

궤적 평활성(Trajectory Smoothness)은 목표 질량중심 속도나 가속도의 급격한 변화가 큰 접촉력과 관절 토크를 발생시킬 수 있으므로 중요하다. 다항식 궤적(Polynomial Trajectories), 스플라인 보간(Spline Interpolation), 제약 최적화(Constrained Optimization)는 연속적인 운동 프로파일을 생성할 수 있다. 제어 아키텍처(Control Architecture)에 따라 가속도 또는 저크(Jerk)의 연속성도 바람직할 수 있다. 평활성 요구사항은 예상하지 못한 교란에 신속하게 대응해야 하는 필요성과 균형을 이루어야 한다.

수직 질량중심 궤적 계획(Vertical CoM Trajectory Planning)은 장애물과 불규칙한 지형을 통과할 때 특히 중요하다. 몸체를 높이면 장애물 위의 통과 여유 공간(Obstacle Clearance)이 증가하고, 몸체를 낮추면 특정 안정성 특성이 개선될 수 있다. 그러나 수직 가속도(Vertical Acceleration)는 수직 접촉력 요구량(Normal Contact-Force Requirements)을 변화시키고 구동기 하중(Actuator Loading)을 증가시킬 수 있다. 따라서 계획기는 목표 몸체 높이(Desired Body Height)를 다리 도달 범위(Leg Reach), 지상고(Ground Clearance), 접촉력, 에너지 소비(Energy Consumption)와 조정해야 한다.

발걸음 계획(Footstep Planning)과 질량중심 궤적 계획은 강하게 결합되어 있다. 발 배치는 미래 지지 형상(Future Support Geometry)을 결정하고, 질량중심 운동은 어떤 발 디딤 위치가 동역학적으로 유용한지에 영향을 미친다. 이러한 요소를 독립적으로 계획하면 서로 양립할 수 없는 명령이 생성될 수 있다. 통합 접근법(Integrated Approaches)은 몸체 운동과 접촉 위치(Contact Locations)를 함께 최적화하거나, 실현 가능한 협조 해(Coordinated Solution)를 얻을 때까지 발걸음 계획기와 질량중심 계획기 사이에서 정보를 반복적으로 교환한다.

접촉 시점(Contact Timing)은 또 다른 필수 계획 변수이다. 입각 단계(Stance Phase)와 유각 단계(Swing Phase)의 지속시간은 지면반력을 언제 적용할 수 있는지를 결정한다. 잘못된 접촉 시점 가정(Contact Timing Assumptions)은 이미 지면과 접촉하지 않는 발에서 힘을 요구하는 궤적을 생성할 수 있다. 따라서 접촉 일정(Contact Schedules)은 보행 생성(Gait Generation), 지형 조건(Terrain Conditions), 실현 가능한 다리 운동(Achievable Leg Motion)과 일치해야 한다. 적응형 접촉 시점 조정(Adaptive Timing)은 실제 접촉 이벤트가 예측과 다를 때 성능을 향상시킬 수 있다.

모델 예측 제어(Model Predictive Control, MPC)는 질량중심 궤적을 반복적으로 갱신하기 위한 실용적인 프레임워크를 제공한다. 각 제어 주기(Control Cycle)에서 최적화기(Optimizer)는 추종 오차(Tracking Errors)와 제어 노력(Control Effort)을 최소화하면서 유한 예측 구간(Finite Horizon)에 걸친 미래 상태와 접촉력을 예측한다. 물리적 제약조건은 최적화 문제(Optimization Problem)에 포함된다. 갱신된 상태 추정값(State Estimates)과 접촉 정보를 이용해 과정을 반복하기 전에 해의 초기 부분만 실행된다.

예측 구간(Prediction Horizon)은 계획 품질(Planning Quality)과 계산 비용(Computational Cost)에 영향을 미친다. 긴 예측 구간은 미래 접촉 전환(Contact Transitions)과 장애물을 미리 고려할 수 있지만 일반적으로 더 많은 계산량을 요구한다. 짧은 예측 구간은 빠른 갱신을 지원하지만 중요한 미래 제약조건을 놓칠 수 있다. 예측 구간의 선택에서는 보행 주파수(Gait Frequency), 로봇 속도(Robot Speed), 사용 가능한 처리 자원(Processing Resources), 지형의 복잡성(Terrain Complexity)을 고려해야 한다. 신뢰성 높은 보행을 위해서는 실시간 실현 가능성(Real-Time Feasibility)이 필수적이다.

유효한 질량중심 궤적이 반드시 실현 가능한 관절 운동(Joint Motion)에 대응하는 것은 아니므로 전신 실현 가능성(Whole-Body Feasibility)을 확인해야 한다. 로봇은 궤적 전체에서 허용 가능한 관절 각도(Joint Angles), 속도(Velocities), 토크(Torques), 다리 작업공간(Leg Workspace)을 유지해야 한다. 역기구학(Inverse Kinematics)과 전신 동역학(Whole-Body Dynamics)은 이러한 한계를 위반하는 구성을 식별할 수 있다. 질량중심 계획기를 전신 제어기(Whole-Body Controller)와 연계하면 추상적인 운동 목표(Abstract Motion Objectives)를 물리적으로 실행 가능한 명령으로 변환하는 데 도움이 된다.

지형 인식 계획(Terrain-Aware Planning)은 경사(Slope), 표면 높이(Surface Height), 마찰(Friction), 발 디딤 위치의 신뢰성(Foothold Reliability)에 따라 질량중심 궤적을 조정한다. 경사진 지형(Inclined Terrain)에서는 접촉 형상(Contact Geometry)에 대한 중력 방향(Gravitational Direction)이 필요한 지지력(Support Forces)을 변화시킨다. 불규칙한 표면에서는 발이 서로 다른 높이와 방향에 위치할 수 있다. 강건한 계획기(Robust Planner)는 수평 지지다각형(Horizontal Support Polygon)에만 의존하지 않고 3차원 접촉 제약조건(Three-Dimensional Contact Constraints)을 평가해야 한다.

탑재하중 구성(Payload Configuration)은 전체 질량(Total Mass), 질량중심 위치(CoM Location), 회전관성(Rotational Inertia)을 변화시켜 궤적의 실현 가능성에 영향을 미친다. 높은 위치에 장착된 검사 센서(Elevated Inspection Sensors)나 관절형 장비(Articulated Equipment)는 가속과 회전 중 토크 요구량(Torque Requirements)을 증가시킬 수 있다. 계획기는 알려진 탑재하중 특성(Payload Properties)을 반영하고 불확실한 질량 분포(Uncertain Mass Distributions)에 대해 적절한 여유를 유지해야 한다. 장비가 몸체에 대해 상대적으로 움직이면 변화하는 질량 특성을 보상하기 위해 궤적을 조정해야 할 수 있다.

에너지 효율(Energy Efficiency)은 질량중심 궤적 계획의 추가적인 목표이다. 과도한 수직 진동(Vertical Oscillation), 급격한 가속(Ab​​rupt Acceleration), 불필요한 몸체 운동(Unnecessary Body Movement)은 기계적 일(Mechanical Work)과 전력 소비(Electrical Power Consumption)를 증가시킬 수 있다. 에너지 인식 계획(Energy-Aware Planning)은 높은 접촉력, 관절 토크 요구량, 빠른 운동 변화를 비용으로 반영할 수 있다. 그러나 에너지 최소화(Energy Minimization)만을 추구하여 균형, 장애물 통과 여유, 교란 억제 능력(Disturbance Rejection Capability)을 저하시켜서는 안 된다.

불확실성 인식 궤적 계획(Uncertainty-Aware Trajectory Planning)은 상태 추정(State Estimation), 지형 형상(Terrain Geometry), 마찰계수(Friction Coefficients), 접촉 시점(Contact Timing)의 오차를 고려한다. 명목상 실현 가능한 궤적(Nominally Feasible Trajectory)도 이러한 값이 예측과 다르면 안전하지 않을 수 있다. 강건 최적화(Robust Optimization)는 추가적인 힘 여유(Force Capacity)를 확보하거나 불확실한 경계 근처에서 운동을 제한할 수 있다. 불확실성 분포(Uncertainty Distributions)가 충분히 규명된 경우에는 확률 제약 접근법(Chance-Constrained Approaches)도 고려할 수 있다.

예상하지 못한 교란으로 원래 운동 계획(Motion Plan)이 유효하지 않게 되면 궤적 재계획(Trajectory Replanning)이 필요하다. 발 미끄러짐(Foot Slipping), 예상하지 못한 장애물(Unanticipated Obstacles), 접촉 손실(Contact Loss), 갑작스러운 탑재하중 이동(Sudden Payload Movement)은 질량중심 가속도와 미래 발 배치의 변경을 요구할 수 있다. 제어기는 물리적 실현 가능성을 유지하면서 궤적을 신속하게 갱신해야 한다. 복구 동작(Recovery Behavior)은 원래의 속도 명령(Velocity Command)이나 검사 목표(Inspection Objective)보다 균형 복원(Balance Restoration)을 우선시할 수 있다.

시뮬레이션 기반 평가(Simulation-Based Evaluation)에서는 질량중심 위치 추종(CoM Position Tracking), 속도 추종(Velocity Tracking), 가속도 요구량(Acceleration Demands), 접촉력(Contact Forces), 관절 토크(Joint Torques), 안정성 관련 지표(Stability-Related Indicators)를 검토해야 한다. 대표적인 시나리오에는 저속 보행(Slow Walking), 트로팅(Trotting), 회전(Turning), 경사면 통과(Slope Traversal), 장애물 통과(Obstacle Negotiation)가 포함된다. 모델 불확실성과 접촉 교란(Contact Disturbances)은 체계적으로 도입해야 한다. 이러한 시험은 단순화된 모델에서는 허용 가능해 보이지만 현실적인 동역학에서는 실패하는 궤적을 식별하는 데 도움이 된다.

실험적 검증(Experimental Validation)은 저속 운동(Low-Speed Motions)에서 시작하여 점진적으로 더 까다로운 궤적을 도입해야 한다. 관절 엔코더(Joint Encoders), 관성 센서(Inertial Sensors), 접촉 추정기(Contact Estimators), 힘 센서(Force Sensors)의 측정값을 계획된 값과 비교할 수 있다. 중요한 지표에는 추종 오차(Tracking Error), 접촉력 사용률(Contact-Force Utilization), 미끄러짐 발생(Slip Occurrence), 에너지 소비(Energy Consumption), 복구 성능(Recovery Performance)이 포함된다. 다양한 탑재하중 구성과 지형 조건에서 반복 시험을 수행하면 실용적인 운용 범위(Practical Operating Envelope)를 설정할 수 있다.

궁극적으로 질량중심 궤적 계획은 보행 목표(Locomotion Objectives)를 균형과 운동 생성(Motion Generation)의 물리적 요구사항에 연결한다. 이는 질량중심 기구학(CoM Kinematics), 중심동역학(Centroidal Dynamics), 접촉 일정 계획(Contact Scheduling), 발걸음 배치(Footstep Placement), 구동기 제약조건(Actuator Constraints), 예측 최적화(Predictive Optimization)를 결합한다. 효과적인 계획은 부드럽고 정확할 뿐 아니라 동역학적으로 실현 가능하고 적응 가능한 궤적을 생성하여 까다로운 산업 환경에서 신뢰성 높은 사족보행 이동(Reliable Quadruped Locomotion)을 지원한다.

## 05.07 CoM Control

![](images/image7.png){width="7.268055555555556in" height="7.268055555555556in"}

질량중심 제어(Center of Mass Control, CoM Control)는 사족보행 로봇(Quadruped Robot)의 전체 질량중심 위치(Position), 속도(Velocity), 가속도(Acceleration)를 조절하여 균형(Balance)을 유지하고 목표 운동(Desired Motion)을 수행하는 기술이다. 이는 계획된 궤적(Planned Trajectories)을 지면반력(Ground Reaction Forces)과 관절 토크(Joint Torques)의 협조적 제어를 통해 물리적으로 실현 가능한 동작으로 변환한다. 효과적인 질량중심 제어는 정지 운용과 보행 중 변화하는 지지 조건(Support Conditions), 불확실한 동역학(Uncertain Dynamics), 외부 교란(External Disturbances), 구동기 한계(Actuator Limitations)에 대응해야 한다.

질량중심 제어의 기본 목표는 동역학적 실현 가능성(Dynamic Feasibility)을 유지하면서 목표 운동과 측정된 운동 사이의 편차(Deviations)를 최소화하는 것이다. 제어기(Controller)는 일반적으로 궤적 계획기(Trajectory Planner)로부터 기준 질량중심 위치(Reference CoM Position), 속도, 가속도를 입력받는다. 제어기는 이러한 기준값을 추정 상태(Estimated States)와 비교하여 보정 동작(Corrective Actions)을 계산한다. 안정성은 추종 정확도(Tracking Accuracy)뿐 아니라 명령된 힘을 사용 가능한 지면 접촉(Ground Contacts)을 통해 생성할 수 있는지에도 달려 있다.

질량중심의 병진 동역학(Translational Dynamics)은 뉴턴의 제2법칙(Newton\'s Second Law)을 따르며, 외력의 합(Sum of External Forces)은 로봇의 전체 질량과 질량중심 가속도의 곱과 같다. 일반적인 보행에서는 지면반력과 중력(Gravity)이 이러한 관계를 지배한다. 제어기는 목표 가속도를 생성하는 데 필요한 합성 접촉력(Resultant Contact Force)을 결정한다. 이후 이 힘은 물리적 접촉 제약조건(Physical Contact Constraints)과 구동기 제약조건을 준수하면서 지지하는 발(Supporting Feet) 사이에 분배되어야 한다.

일반적인 질량중심 제어 접근법은 피드포워드 가속도(Feedforward Acceleration)와 비례 및 미분 피드백(Proportional and Derivative Feedback)을 결합한다. 피드포워드 항(Feedforward Terms)은 계획된 궤적에 필요한 힘을 미리 예측하고, 피드백(Feedback)은 위치 및 속도 오차를 보정한다. 결과적으로 생성된 가속도 명령(Acceleration Command)은 로봇의 추정 질량(Estimated Mass)을 이용하여 목표 합력(Desired Net Force)으로 변환할 수 있다. 제어 이득(Controller Gains)은 추종 응답성(Tracking Responsiveness), 교란 억제(Disturbance Rejection), 센서 잡음 민감도(Sensor Noise Sensitivity), 구동기 한계 사이에서 균형을 유지해야 한다.

비례-미분 제어(Proportional-Derivative Control, PD Control)는 질량중심 운동을 조절하기 위한 실용적인 기반을 제공한다. 비례 성분(Proportional Component)은 위치 오차(Position Error)에 반응하고, 미분 성분(Derivative Component)은 속도 오차(Velocity Error)를 줄이며 감쇠(Damping)를 제공한다. 지나치게 높은 이득은 급격한 힘 명령(Force Commands), 진동(Oscillation), 구동기 포화(Actuator Saturation)를 발생시킬 수 있다. 반대로 이득이 너무 낮으면 응답이 느려지고 교란 복구(Disturbance Recovery) 성능이 저하될 수 있다. 따라서 이득 선정(Gain Selection)에서는 접촉 강성(Contact Stiffness), 로봇 질량(Robot Mass), 제어 루프 주파수(Control-Loop Frequency)를 고려해야 한다.

질량중심 제어는 지면반력이 병진운동(Translation)과 회전운동(Rotation) 모두에 영향을 미치므로 각운동량 조절(Angular Momentum Regulation)과 분리할 수 없다. 발 접촉 위치(Foot Contact Locations)에 작용하는 힘은 질량중심을 기준으로 모멘트(Moments)를 발생시킨다. 목표 합력(Desired Net Force)을 달성하더라도 회전 효과(Rotational Effects)를 무시하는 제어기는 몸체 방향(Body Orientation)을 불안정하게 만들 수 있다. 따라서 협조 제어(Coordinated Control)는 피치(Pitch), 롤(Roll), 요(Yaw) 동역학을 고려하면서 합성 접촉력과 모멘트를 함께 조절해야 한다.

중심동역학(Centroidal Dynamics)은 질량중심의 병진운동과 전신 각운동량(Whole-Body Angular Momentum)을 통합적으로 표현한다. 제어기는 이러한 방정식을 이용하여 목표 선가속도(Desired Linear Acceleration)와 각운동량 변화(Angular Momentum Evolution)를 만족하는 접촉력을 결정한다. 이 접근법은 몸체 방향이 변화하거나 지지 접촉(Support Contacts)이 비대칭인 경우 특히 유용하다. 그 효과는 정확한 질량 특성(Mass Properties), 신뢰성 높은 접촉 추정(Contact Estimates), 동역학적으로 실현 가능한 힘 분배(Dynamically Feasible Force Distributions)에 의존한다.

접촉력 최적화(Contact-Force Optimization)는 목표 질량중심 거동(Desired CoM Behavior)을 개별 발의 힘(Individual Foot Forces)으로 변환한다. 최적화 문제(Optimization Problem)는 힘의 크기(Force Magnitude), 추종 오차(Tracking Error), 선호 하중 분배 패턴(Preferred Loading Patterns)과의 편차를 최소화할 수 있다. 제약조건은 음수가 아닌 수직력(Nonnegative Normal Forces), 마찰 한계(Friction Limits), 허용 접촉 상태(Allowable Contact States)를 강제한다. 발의 힘과 다리 자코비안(Leg Jacobians) 사이의 관계를 통해 관절 토크 한계(Joint Torque Limits)도 포함할 수 있다. 결과 명령은 각 입각 단계(Stance Phase) 전체에서 실현 가능해야 한다.

정적 기립(Static Standing) 중 질량중심 제어는 주로 작은 교란을 보상하면서 목표 몸체 위치(Desired Body Position)를 유지한다. 네 개의 지지 발은 접촉력을 재분배하고 몸체 방향을 조절할 수 있는 기회를 제공한다. 그러나 여러 접촉력 조합이 평형(Equilibrium)을 만족할 수 있으므로 힘 분배(Force Distribution)는 일반적으로 유일하지 않다. 제어기는 불필요한 관절 토크, 불균등한 발 압력(Uneven Foot Pressure), 구동기 과열(Actuator Overheating)을 방지하는 물리적으로 합리적인 하중 분배 패턴(Loading Patterns)을 선택해야 한다.

저속 보행(Slow Walking) 중 질량중심 제어는 변화하는 지지다각형(Support Polygons)에 맞춰 몸체 하중 이동(Body Weight Transfer)을 조정한다. 발이 유각 단계(Swing Phase)에 진입하기 전에 제어기는 질량중심을 나머지 지지 영역(Remaining Support Region) 쪽으로 이동시킬 수 있다. 이러한 동작은 전도 위험(Tipping Risk)을 줄이고 다음 접촉 전환(Contact Transition)을 준비한다. 관절 운동(Joint Motion), 지형 불규칙성(Terrain Irregularities), 추정 오차(Estimation Errors)가 실제 질량중심 궤적을 변화시킬 수 있으므로 하중 이동 전체에서 피드백 제어(Feedback Control)가 지속되어야 한다.

동적 보행(Dynamic Gaits)은 접촉 기회(Contact Opportunities)가 빠르게 변화하므로 더욱 적극적인 질량중심 조절(CoM Regulation)이 필요하다. 트로팅(Trotting)에서는 대각선 발 쌍(Diagonal Foot Pairs)이 몸체 운동을 지지하고 운동량(Momentum)을 조절하는 힘을 생성해야 한다. 제어기는 정적 지지다각형 조건(Static Support Polygon Conditions)에만 의존할 수 없다. 대신 질량중심 가속도, 접촉 시점(Contact Timing), 미래 발 디딤 위치(Future Foothold Placement)를 조정하여 보행 주기(Gait Cycle) 전체에서 복구 가능한 운동(Recoverable Motion)을 유지해야 한다.

모델 예측 제어(Model Predictive Control, MPC)는 미래 접촉 전환(Future Contact Transitions)을 예측하고 물리적 제약조건(Physical Constraints)을 강제할 수 있으므로 질량중심 제어에 널리 사용된다. MPC는 유한 예측 구간(Finite Horizon)에서 질량중심 상태(CoM States)와 접촉력을 예측하면서 추종 오차와 제어 노력(Control Effort)을 최소화한다. 갱신된 측정값(Updated Measurements)은 각 최적화 주기(Optimization Cycle)에 반영된다. 이러한 예측 구조(Predictive Structure)는 가속, 회전, 변화하는 지형 조건에서 협조적인 안정화(Coordinated Stabilization)를 지원한다.

MPC의 성능은 모델 정확도(Model Accuracy), 예측 구간(Prediction Horizon), 계산 자원(Computational Resources), 최적화 신뢰성(Optimization Reliability)에 따라 달라진다. 단순화된 중심동역학 모델(Simplified Centroidal Models)은 계산량을 줄일 수 있지만 중요한 관절 수준 동역학(Joint-Level Dynamics)을 생략할 수 있다. 긴 예측 구간은 미래 이벤트에 대한 예측 능력을 향상시키지만 솔버 요구량(Solver Demands)을 증가시킨다. 실시간 구현(Real-Time Implementation)은 제어 명령이 마감시간(Deadlines) 전에 제공되도록 보장해야 한다. 솔버 실패(Solver Failures)가 발생하면 제어되지 않은 상태로 계속 진행하는 대신 안전한 대체 동작(Safe Fallback Behavior)을 수행해야 한다.

전신 제어(Whole-Body Control, WBC)는 목표 질량중심 가속도(Desired CoM Accelerations)와 접촉력을 협조된 관절 토크(Coordinated Joint Torques) 또는 운동 명령(Motion Commands)으로 변환한다. 전신 제어는 다물체 동역학(Multibody Dynamics), 기구학적 제약조건(Kinematic Constraints), 관절 한계(Joint Limits), 접촉 조건(Contact Conditions)을 고려한다. 계층적 최적화(Hierarchical Optimization)는 자세 조정(Posture Adjustment)과 같은 부차적 목표(Secondary Objectives)보다 균형 유지와 접촉 유지에 우선순위를 부여할 수 있다. 질량중심 제어기와 전신 제어기는 상충하는 명령을 방지하기 위해 일관된 상태 추정값과 접촉 가정을 사용해야 한다.

질량중심 위치와 속도를 항상 직접 측정할 수 있는 것은 아니므로 상태 추정(State Estimation)은 질량중심 제어 품질에 큰 영향을 미친다. 관절 엔코더(Joint Encoders), 관성측정장치(Inertial Measurement Units, IMUs), 접촉 센서(Contact Sensors), 힘 추정값(Force Estimates)은 상호 보완적인 정보를 제공한다. 필터링(Filtering)은 이러한 측정값을 결합하여 몸체 운동(Body Motion)과 지지 조건(Support Conditions)을 추정한다. 추정 지연(Estimation Delays), 바이어스(Bias), 잘못된 접촉 분류(Incorrect Contact Classification)는 특히 빠른 보행 전환(Rapid Gait Transitions) 중 피드백 오차(Feedback Errors)를 발생시킬 수 있다.

외부 교란 억제(External Disturbance Rejection)는 실용적인 질량중심 제어의 핵심 요구사항이다. 예상하지 못한 밀림(Unexpected Pushes), 불규칙한 지면 충격(Uneven Ground Impacts), 탑재하중 이동(Payload Movements)은 로봇의 운동량을 변화시킬 수 있다. 제어기는 지면반력을 재분배하거나 몸체 자세(Body Posture)를 조정하거나 보정 발 배치(Corrective Foot Placement)를 요청하여 대응할 수 있다. 작은 교란은 발걸음 없이 억제할 수 있는 경우가 많지만, 큰 교란은 원래 운동 계획(Original Motion Plan)을 변경하는 협조적 복구 동작(Coordinated Recovery Actions)이 필요할 수 있다.

구동기 제약조건(Actuator Constraints)은 실현 가능한 질량중심 제어 동작의 범위를 결정한다. 관절 토크 포화(Joint Torque Saturation), 모터 속도 한계(Motor Speed Limits), 동력전달 효율(Transmission Efficiency), 열적 제약조건(Thermal Restrictions)은 로봇이 요청된 접촉력을 생성하지 못하게 할 수 있다. 제어기는 명령을 발행하기 전에 이러한 한계를 고려해야 한다. 사용 가능한 힘 생성 능력(Available Force Capacity)이 감소하면 실현 불가능한 토크를 반복적으로 명령하는 것보다 가속도 요구량을 줄이거나 궤적을 수정하는 것이 일반적으로 더 안전하다.

마찰 불확실성(Friction Uncertainty)은 산업용 표면에서의 질량중심 제어에 추가적인 어려움을 발생시킨다. 매끄러운 바닥(Smooth Floors), 젖은 포장면(Wet Pavement), 느슨한 자갈(Loose Gravel), 오염된 지형(Contaminated Terrain)은 서로 다른 접지 조건(Traction Conditions)을 제공한다. 과도한 접선방향 힘 명령(Tangential Force Commands)은 발 미끄러짐(Foot Slipping)을 발생시키고 가정된 지지 모델(Support Model)을 무효화할 수 있다. 마찰 인식 제어(Friction-Aware Control)는 접촉력을 보수적인 실현 가능 영역(Conservative Feasible Regions)으로 제한하고 접촉 측정값이 표면 조건의 변화를 나타낼 때 적응한다.

탑재하중 변화(Payload Changes)는 전체 질량(Total Mass), 질량중심 위치(CoM Location), 회전관성(Rotational Inertia)을 변화시켜 질량중심 제어에 영향을 미친다. 높은 위치에 장착된 검사 센서(Elevated Inspection Sensors)나 관절형 장비(Articulated Equipment)는 가속과 몸체 안정화(Body Stabilization)에 필요한 토크를 증가시킬 수 있다. 제어기는 탑재하중 구성이 변경될 때 관련 동역학 매개변수(Dynamic Parameters)를 갱신해야 한다. 적응형 추정(Adaptive Estimation)은 불확실한 질량 특성(Uncertain Mass Properties)을 보상하는 데 도움이 될 수 있지만, 매개변수 갱신(Parameter Updates)은 제한된 범위 내에서 이루어져야 하며 제어 안정성(Control Stability)을 저하시켜서는 안 된다.

에너지 인식 질량중심 제어(Energy-Aware CoM Control)는 불필요한 구동기 노력(Actuator Effort) 없이 목표 운동을 달성하는 것을 추구한다. 과도한 보정 가속도(Corrective Accelerations), 진동성 피드백(Oscillatory Feedback), 불균등한 접촉 하중(Uneven Contact Loading)은 전력 소비(Power Consumption)와 기계적 마모(Mechanical Wear)를 증가시킬 수 있다. 최적화 목적함수(Optimization Objectives)는 큰 접촉력, 빠른 힘 변화(Rapid Force Variations), 관절 토크 요구량에 비용을 부여할 수 있다. 에너지 절감(Energy Reduction)은 균형 유지(Balance Preservation), 접촉 실현 가능성(Contact Feasibility), 안전한 교란 복구(Safe Disturbance Recovery)보다 낮은 우선순위를 가져야 한다.

제어 강건성(Control Robustness)을 확보하려면 모델링 오차(Modeling Errors), 센서 잡음(Sensor Noise), 통신 지연(Communication Latency), 예상하지 못한 접촉 변화(Unexpected Contact Changes)를 명시적으로 고려해야 한다. 보수적인 힘 여유(Conservative Force Margins), 제한된 피드백 이득(Bounded Feedback Gains), 교란 관측기(Disturbance Observers), 신뢰성 높은 상태 추정은 불확실성에 대한 허용 능력을 향상시킬 수 있다. 제어기는 자신의 가정이 더 이상 유효하지 않은 상황을 인식하고 더 안전한 운용 조건(Safer Operating Conditions)으로 전환해야 한다. 강건성은 즉각적인 사람의 개입 없이 이루어지는 자율 운용(Autonomous Operation)에서 특히 중요하다.

시뮬레이션 기반 개발(Simulation-Based Development)은 실제 시험(Physical Testing) 전에 다양한 운용 조건에서 질량중심 제어기를 평가할 수 있도록 한다. 대표적인 시나리오에는 기립(Standing), 걷기(Walking), 트로팅(Trotting), 가속(Acceleration), 회전(Turning), 경사면 통과(Slope Traversal), 외부 교란(External Disturbances)이 포함된다. 엔지니어는 추종 오차(Tracking Errors), 접촉력(Contact Forces), 관절 토크(Joint Torques), 몸체 방향(Body Orientation), 복구 거동(Recovery Behavior)을 검토해야 한다. 매개변수 변화(Parameter Variations)와 센서 교란(Sensor Disturbances)은 정상 조건(Nominal Conditions)에서 드러나지 않을 수 있는 취약점을 발견하는 데 도움이 된다.

실험적 검증(Experimental Validation)은 제어된 기립(Controlled Standing)과 저속 운동(Low-Speed Movements)에서 시작하여 점차 까다로운 동적 작업(Dynamic Tasks)으로 진행해야 한다. 기록된 질량중심 추정값(CoM Estimates), 명령된 힘(Commanded Forces), 측정된 관절 토크(Measured Joint Torques), 접촉 이벤트(Contact Events)를 제어기 예측값(Controller Predictions)과 비교해야 한다. 중요한 지표에는 추종 정확도(Tracking Accuracy), 교란 복구 시간(Disturbance Recovery Time), 힘 사용률(Force Utilization), 진동(Oscillation), 에너지 소비(Energy Consumption)가 포함된다. 시험은 대표적인 탑재하중(Payloads), 지형 조건(Terrain Conditions), 운용 온도(Operating Temperatures)를 포함해야 한다.

궁극적으로 질량중심 제어는 궤적 계획(Trajectory Planning)을 사족보행 이동(Quadruped Locomotion)의 물리적 실행(Physical Execution)과 연결한다. 이는 병진 동역학(Translational Dynamics), 각운동량 조절(Angular Momentum Regulation), 접촉력 최적화(Contact-Force Optimization), 예측 제어(Predictive Control), 전신 협조 제어(Whole-Body Coordination), 상태 추정(State Estimation)을 통합한다. 신뢰성 높은 구현(Reliable Implementation)은 기계적 제약조건(Mechanical Constraints)과 환경적 제약조건(Environmental Constraints)을 준수하면서 균형을 유지한다. 이러한 능력은 정밀 위치 설정(Precise Positioning), 교란 복구(Disturbance Recovery), 신뢰성 높은 산업용 사족보행 로봇 운용(Dependable Industrial Quadruped Operation)을 가능하게 한다.

## 05.08 Balance Metrics

![](images/image8.png){width="7.268055555555556in" height="7.268055555555556in"}

균형 지표(Balance Metrics)는 사족보행 로봇(Quadruped Robot)이 평형(Equilibrium)을 얼마나 효과적으로 유지하고, 명령된 운동(Commanded Motion)을 추종하며, 외부 교란(External Disturbances)으로부터 회복하는지를 평가하기 위한 정량적 측정 기준(Quantitative Measures)을 제공한다. 이러한 지표는 복잡한 기계적 거동(Mechanical Behavior)을 측정 가능한 지표(Measurable Indicators)로 변환하여 설계 비교(Design Comparison), 제어기 튜닝(Controller Tuning), 운용 검증(Operational Validation)을 지원한다. 안정성은 접촉 형상(Contact Geometry), 운동량(Momentum), 구동기 성능(Actuator Capability), 지형 조건(Terrain Conditions), 미래 복구 가능성(Future Recovery Opportunities)에 의존하므로 단일 지표만으로 균형을 완전히 설명할 수는 없다.

정적 안정성 여유(Static Stability Margin)는 질량중심(Center of Mass, CoM)의 수직 투영점(Vertical Projection)과 지지다각형(Support Polygon)의 가장 가까운 경계 사이의 거리를 측정한다. 양의 안정성 여유(Positive Stability Margin)는 이상적인 정적 가정(Ideal Static Assumptions)하에서 잠재적인 전도 경계(Tipping Boundary)로부터 기하학적 여유(Geometric Clearance)가 존재함을 나타낸다. 안정성 여유가 0이면 한계 구성(Limiting Configuration)을 의미하며, 음수이면 투영점이 지지 영역(Support Region) 밖에 있음을 나타낸다. 이 지표는 특히 기립(Standing)과 저속 보행(Slow Walking) 중 유용하다.

정규화 안정성 여유(Normalized Stability Margin)는 지지 영역의 특성 치수(Characteristic Dimension)에 대한 상대적인 기하학적 여유를 나타낸다. 정규화(Normalization)를 이용하면 몸체 크기(Body Size)와 발 배치(Foot Placement)가 서로 다른 로봇 사이에서도 비교할 수 있다. 그러나 정규화 기준 길이(Reference Length)의 선택에 따라 서로 다른 값이 생성되므로 사용된 기준을 명확하게 문서화해야 한다. 정규화된 안정성 여유도 여전히 기하학적 지표(Geometric Indicator)이므로 마찰(Friction), 운동량(Momentum), 구동기 한계(Actuator Limitations)를 독립적으로 고려하지는 못한다.

종방향 및 횡방향 안정성 여유(Longitudinal and Lateral Stability Margins)는 전후 방향(Forward-Backward)과 좌우 방향(Side-to-Side)의 전도 저항(Tipping Resistance)을 구분한다. 이러한 방향별 측정값(Directional Measures)은 사족보행 로봇이 회전(Turning), 발걸음(Stepping), 검사 위치 설정(Inspection Positioning) 중 비대칭 지지 형상(Asymmetric Support Geometry)을 경험하는 경우가 많기 때문에 유용하다. 로봇은 종방향 여유가 충분하더라도 횡방향 여유가 제한적일 수 있다. 따라서 방향별 안정성 여유는 단일 최소 거리 값보다 실제 제어에 활용하기 좋은 정보를 제공한다.

영모멘트점 여유(Zero Moment Point Margin, ZMP Margin)는 추정된 ZMP와 허용 가능한 지지 영역(Admissible Support Region)의 경계 사이의 거리를 측정한다. 적절한 접촉 가정(Contact Assumptions)하에서 이 지표는 필요한 접촉 렌치(Contact Wrench)가 전도와 관련된 기하학적 한계(Tipping-Related Geometric Limit)에 얼마나 가까운지를 나타낸다. ZMP 여유는 제어된 동적 보행(Controlled Dynamic Walking) 중 유용하지만, 비행 구간(Flight Phases), 비동일평면 접촉(Noncoplanar Contacts), 강한 회전운동(Strongly Rotational Motion)에서는 해석이 제한된다.

압력중심(Center of Pressure, CoP)은 수직 지면 하중(Normal Ground Loading)이 작용하는 유효 위치(Effective Location)에 관한 정보를 제공한다. 압력중심 위치의 변화는 로봇이 자세를 변경하거나 외부 교란에 대응할 때 발생하는 지지력 재분배(Support Force Redistribution)를 나타낼 수 있다. 압력중심 궤적(CoP Trajectories)을 예상 지지 영역(Expected Support Regions)과 비교하면 하중 전달 한계(Load-Transfer Limits)에 접근하는 상황을 감지할 수 있다. 그러나 임의의 동적 접촉 조건(Arbitrary Dynamic Contact Conditions)에서 CoP와 ZMP를 항상 동일한 개념으로 취급해서는 안 된다.

질량중심 추종 오차(CoM Tracking Error)는 목표 질량중심 위치(Desired CoM Position)와 추정된 질량중심 위치(Estimated CoM Position) 사이의 차이를 측정한다. 평균제곱근오차(Root Mean Square Error, RMSE), 최대 절대오차(Maximum Absolute Error), 방향별 추종 오차(Directional Tracking Errors)는 제어기 성능(Controller Performance)을 특성화할 수 있다. 속도 및 가속도 추종 오차(Velocity and Acceleration Tracking Errors)는 과도 응답(Transient Behavior)에 관한 보완적인 정보를 제공한다. 로봇이 과도한 접촉력을 요구하거나 구동기 포화(Actuator Saturation)에 접근한다면 위치 오차가 작더라도 반드시 안정적인 운용을 의미하지는 않는다.

몸체 방향 오차(Body Orientation Error)는 목표 피치(Pitch), 롤(Roll), 요(Yaw)와 실제 값 사이의 편차를 측정한다. 이러한 물리량은 보행, 회전, 교란 복구(Disturbance Recovery) 중 제어기가 회전운동(Rotational Motion)을 얼마나 효과적으로 조절하는지 평가하는 데 도움이 된다. 최대 각도 오차(Peak Angular Error)와 정착 시간(Settling Time)은 갑작스러운 외란(Perturbations) 이후 특히 유용한 정보를 제공한다. 병진 동역학(Translational Dynamics)과 회전 동역학(Rotational Dynamics)은 기계적으로 결합되어 있으므로 방향 지표는 질량중심 운동과 함께 해석해야 한다.

각운동량 지표(Angular Momentum Metrics)는 로봇의 질량중심을 기준으로 한 회전 거동(Rotational Behavior)을 정량화한다. 중심 각운동량(Centroidal Angular Momentum)의 크기와 변화율(Rate of Change)은 급격한 몸체 회전(Aggressive Body Rotation)이나 불충분한 회전 조절(Insufficient Rotational Regulation)을 나타낼 수 있다. 과도한 각운동량은 복구를 위해 상당한 미래 접촉 모멘트(Future Contact Moments)를 요구할 수 있다. 이러한 지표는 트로팅(Trotting), 급격한 회전(Rapid Turning), 장애물 통과(Obstacle Traversal), 서로 다른 지지 구성(Support Configurations) 사이의 전환에서 특히 중요하다.

포획점 지표(Capture Point Metrics, CP Metrics)는 단순화된 진자 가정(Simplified Pendulum Assumptions)하에서 질량중심 위치와 속도를 모두 반영하여 동적 균형(Dynamic Balance)을 평가한다. 예측된 포획점(Predicted Capture Point)과 실현 가능한 미래 발 디딤 영역(Feasible Future Foothold Region) 사이의 거리는 보정 발걸음(Corrective Stepping)이 가능한지를 나타낼 수 있다. 이러한 측정값은 정적 기하학적 안정성 여유(Static Geometric Margins)를 넘어서는 유용한 정보를 제공한다. 신뢰성은 기반 모델(Underlying Model)의 유효성과 가정된 접촉 조건에 따라 달라진다.

접촉력 사용률(Contact-Force Utilization)은 균형과 보행을 위해 사용 가능한 지면반력 용량(Ground Reaction Force Capacity)의 어느 정도가 필요한지를 평가한다. 각 지지 발에서 수직력 분포(Normal-Force Distribution), 접선방향 힘 요구량(Tangential-Force Demand), 마찰원뿔 사용률(Friction-Cone Utilization)을 모니터링할 수 있다. 사용률이 높으면 추가적인 외부 교란에 대응할 수 있는 여유 능력(Reserve Capacity)이 감소했음을 의미한다. 로봇은 기하학적으로 안정적인 상태에서도 접지력 한계(Traction Limits)에 근접하여 작동할 수 있으므로 힘 기반 지표(Force-Based Metrics)가 필수적이다.

미끄러짐 지표(Slip Metrics)는 고착 접촉(Sticking Contact)에 대한 가정이 성립하지 않는 상황을 특성화한다. 유용한 지표에는 미끄러짐 발생(Slip Occurrence), 추정 미끄러짐 속도(Estimated Slip Velocity), 누적 발 변위(Accumulated Foot Displacement), 미끄러짐이 발생한 입각 시간 비율(Percentage of Stance Time Affected by Slipping)이 포함된다. 이러한 측정값은 부적절한 힘 분배(Poor Force Distribution)로 발생한 균형 문제와 불충분한 표면 마찰(Insufficient Surface Friction)로 발생한 문제를 구분하는 데 도움이 된다. 신뢰성 높은 미끄러짐 감지(Slip Detection)를 위해서는 상태 추정 오차(State-Estimation Errors)와 유연한 접촉 거동(Compliant Contact Behavior)을 신중하게 처리해야 한다.

구동기 사용률(Actuator Utilization)은 운용 중 사용 가능한 관절 토크(Joint Torque), 속도(Speed), 전력 용량(Power Capacity)의 사용 비율을 측정한다. 높은 토크 사용률(Torque Utilization)은 질량중심 추종이 정확하더라도 교란 억제 능력(Disturbance-Rejection Capability)이 제한적임을 나타낼 수 있다. 열적 제약조건(Thermal Restrictions)이 지속 가능한 성능(Sustainable Performance)에 영향을 미치므로 연속 정격(Continuous Ratings)과 최대 정격(Peak Ratings)은 별도로 평가해야 한다. 관절 수준 사용률 지표(Joint-Level Utilization Metrics)는 균형 평가를 기계적 신뢰성(Mechanical Reliability) 및 에너지 관리(Energy Management)와 연결한다.

교란 복구 시간(Disturbance Recovery Time)은 외부 교란 이후 로봇이 허용 가능한 운용 상태(Acceptable Operating Condition)로 얼마나 빠르게 복귀하는지를 측정한다. 복구 기준(Recovery Criteria)에는 질량중심 추종 오차, 몸체 방향, 속도 편차(Velocity Deviation), 접촉 안정성(Contact Stability)이 포함될 수 있다. 의미 있는 비교를 위해서는 교란 크기(Disturbance Magnitude), 방향(Direction), 작용 지속시간(Application Duration)을 명시해야 한다. 로봇이 안전하지 않은 접촉력이나 과도한 관절 하중을 경험한다면 복구 시간만으로는 성능을 충분히 평가할 수 없다.

최대 복구 가능 교란(Maximum Recoverable Disturbance)은 정의된 조건에서 균형 강건성(Balance Robustness)을 직접적으로 측정한다. 이는 가해진 충격량(Applied Impulse), 외력(External Force), 교란으로 인한 속도 변화(Disturbance-Induced Velocity Change)로 표현할 수 있다. 실험적 평가(Experimental Evaluation)에서는 초기 자세(Initial Posture), 보행 유형(Gait), 접촉 표면(Contact Surfaces), 허용된 복구 동작(Permitted Recovery Actions)을 명시해야 한다. 보정 발걸음을 허용하는 로봇은 기존 발 디딤 위치(Original Footholds)를 유지해야 하는 로봇보다 더 큰 교란을 견딜 수 있다.

균형 지표는 접촉 전환 성능(Contact-Transition Performance)도 고려해야 한다. 예상하지 못한 접촉 손실(Unexpected Loss of Contact), 지연된 착지(Delayed Touchdown), 과도한 충격력(Excessive Impact Forces)은 계획된 운동량 조절(Planned Momentum Regulation)을 방해할 수 있다. 접촉 시점 오차(Contact Timing Error), 착지 속도(Touchdown Velocity), 최대 충격력(Peak Impact Force), 접촉 후 안정화 거동(Post-Contact Settling Behavior)은 유용한 지표를 제공한다. 이러한 측정값은 짧은 접촉 이벤트(Contact Events)가 사용 가능한 안정화 힘(Stabilization Forces)에 큰 영향을 미치는 동적 보행(Dynamic Gaits)에서 특히 중요하다.

에너지 관련 지표(Energy-Related Metrics)는 균형을 유지하는 데 필요한 기계적 비용(Mechanical Cost)과 전기적 비용(Electrical Cost)을 정량화한다. 관절 전력 소비(Joint Power Consumption), 토크 변화(Torque Variation), 교란 복구 중 사용된 에너지(Energy Used During Disturbance Recovery)는 비효율적인 안정화 거동(Inefficient Stabilization Behavior)을 나타낼 수 있다. 이동 비용(Cost of Transport, CoT)은 이동 거리에 따른 보행 효율(Locomotion Efficiency)을 비교하는 데 유용하지만 균형 품질(Balance Quality)을 직접 측정하지는 않는다. 따라서 에너지 지표는 안정성 및 복구 지표를 대체하는 것이 아니라 보완해야 한다.

지형 의존 지표(Terrain-Dependent Metrics)는 균형 성능이 경사(Slope), 표면 컴플라이언스(Surface Compliance), 마찰(Friction), 접촉 형상(Contact Geometry)에 따라 변화하기 때문에 필요하다. 최대 유지 가능 경사각(Maximum Sustainable Inclination), 성공적인 지형 통과율(Successful Traversal Rate), 지정된 표면에서의 교란 허용 능력(Disturbance Tolerance)은 실제 성능을 특성화할 수 있다. 비교에는 일관된 지형 설명(Terrain Descriptions)과 운용 조건(Operating Conditions)을 사용해야 한다. 단단한 실험실 바닥(Rigid Laboratory Floor)에서 측정한 균형 점수를 느슨한 자갈(Loose Gravel)이나 불규칙한 지면(Irregular Ground)의 성능으로 자동 적용할 수는 없다.

탑재하중 민감도 지표(Payload Sensitivity Metrics)는 장비 질량(Equipment Mass)이나 장착 위치(Mounting Position)가 변경될 때 균형 성능이 어떻게 변화하는지를 정량화한다. 대표적인 탑재하중 구성(Payload Configurations)에 대해 질량중심 변위(CoM Displacement), 안정성 여유 감소(Stability-Margin Reduction), 토크 사용률(Torque Utilization), 복구 시간 변화(Recovery-Time Variation)를 평가할 수 있다. 이러한 측정값은 높은 위치에 센서(Elevated Sensors)나 관절형 계측 장비(Articulated Instruments)를 탑재하는 산업용 검사 사족보행 로봇(Industrial Inspection Quadrupeds)에 특히 중요하다. 시험에는 비대칭 탑재하중(Asymmetric Payloads)과 변화하는 탑재하중 배치(Changing Payload Arrangements)가 포함되어야 한다.

추정된 질량중심 위치, 접촉력, 지형 특성에는 오차가 포함되므로 균형 측정값에는 불확실성(Uncertainty)이 함께 제시되어야 한다. 신뢰구간(Confidence Intervals), 추정 공분산(Estimation Covariance), 센서 보정 기록(Sensor Calibration Records)은 관측된 차이가 의미 있는지 판단하는 데 도움이 된다. 불확실한 상태 추정값(Uncertain State Estimates)에서 계산한 지표를 정확한 물리량(Exact Physical Quantities)으로 제시해서는 안 된다. 검증된 불확실성 경계(Validated Uncertainty Bounds)를 이용하여 보수적인 운용 한계(Conservative Operating Limits)를 설정할 수 있다.

복합 균형 점수(Composite Balance Score)는 여러 정규화 지표(Normalized Metrics)를 결합하여 단일 운용 지표(Operational Indicator)를 생성할 수 있다. 가능한 구성요소에는 안정성 여유(Stability Margin), 추종 정확도(Tracking Accuracy), 힘 여유(Force Reserve), 구동기 사용률(Actuator Utilization), 복구 성능(Recovery Performance)이 포함된다. 가중계수(Weighting Factors)는 목표 임무(Intended Mission)와 안전 우선순위(Safety Priorities)를 반영해야 한다. 그러나 지표를 통합하면 중요한 고장(Critical Failures)이 가려질 수 있으므로 필수 안전 임계값(Mandatory Safety Thresholds)은 허용 가능한 전체 점수에 평균화하지 않고 독립적으로 적용해야 한다.

시뮬레이션 기반 평가(Simulation-Based Evaluation)는 반복 가능한 보행 패턴(Gait Patterns), 지형 조건(Terrain Conditions), 교란 시나리오(Disturbance Scenarios)에서 균형 지표를 측정할 수 있도록 한다. 엔지니어는 동일한 초기 상태(Initial States)와 외란(Perturbations)을 이용하여 제어기를 비교하면서 질량중심 운동(CoM Motion), 접촉력(Contact Forces), 각운동량(Angular Momentum), 구동기 하중(Actuator Loading)을 검토할 수 있다. 매개변수 민감도 분석(Parameter Sensitivity Studies)은 취약한 운용 영역(Fragile Operating Regions)을 식별하는 데 도움이 된다. 운용 한계를 설정하기 전에 시뮬레이션 결과를 실제 물리적 실험(Physical Experiments)으로 검증해야 한다.

실험적 균형 시험(Experimental Balance Testing)은 로봇 구성(Robot Configuration), 탑재하중(Payload), 보행 유형(Gait), 표면 조건(Surface Conditions), 교란 특성(Disturbance Characteristics)을 명시하는 표준화된 절차(Standardized Procedures)를 따라야 한다. 접촉 충격(Contact Impacts)과 과도 응답(Transient Responses)을 포착할 수 있도록 충분한 샘플링 주파수(Sampling Frequency)로 측정값을 동기화하고 기록해야 한다. 변동성(Variability)을 정량화하려면 반복 시험(Repeated Trials)이 필요하다. 전도(Tipping), 미끄러짐(Slipping), 구동기 한계(Actuator Limits)에 접근하는 시험에서는 안전 장비(Safety Equipment)와 통제된 시험 환경(Controlled Test Environments)이 필수적이다.

궁극적으로 균형 지표(Balance Metrics)는 이론적 안정성(Theoretical Stability), 제어기 성능(Controller Performance), 실제 로봇 신뢰성(Practical Robot Reliability) 사이의 정량적 연결을 확립한다. 기하학적 안정성 여유(Geometric Margins)는 지지 여유(Support Clearance)를 설명하고, 동적 지표(Dynamic Measures)는 운동량과 복구 능력(Momentum and Recovery)을 특성화하며, 힘 기반 지표(Force-Based Indicators)는 물리적 한계(Physical Limitations)를 나타낸다. 종합적인 평가(Comprehensive Evaluation)는 이러한 상호 보완적 관점을 결합하여 안전한 운용 범위(Safe Operating Envelopes)를 정의하고 산업 환경에서 신뢰성 높은 사족보행 이동(Dependable Quadruped Locomotion)을 지원한다.

## 05.09 Payload Effects

![](images/image9.png){width="7.268055555555556in" height="7.268055555555556in"}

탑재하중 영향(Payload Effects)은 추가 장비, 운반 물품, 변화하는 질량 분포(Mass Distribution)가 사족보행 로봇(Quadruped Robot)의 질량중심(Center of Mass, CoM), 안정성(Stability), 보행 성능(Locomotion Performance)에 어떤 영향을 미치는지를 설명한다. 탑재하중(Payload)에는 검사 센서(Inspection Sensors), 로봇 매니퓰레이터(Robotic Manipulators), 배터리(Batteries), 통신 장치(Communication Devices), 운반 물체(Transported Objects)가 포함될 수 있다. 탑재하중의 영향은 전체 중량(Total Weight)을 넘어 장착 위치(Mounting Position), 회전관성(Rotational Inertia), 구조적 유연성(Structural Flexibility), 동적 움직임(Dynamic Movement)에 따라 로봇의 거동을 크게 변화시킬 수 있다.

로봇과 탑재하중의 결합 질량중심(Combined CoM)은 각각의 질량중심에 대한 질량 가중 평균(Mass-Weighted Average)으로 결정된다. 탑재하중을 추가하면 전체 질량중심은 탑재하중의 장착 위치 방향으로 이동하며, 이동량은 탑재하중과 로봇 사이의 질량비(Payload-to-Robot Mass Ratio)에 따라 달라진다. 상대적으로 가벼운 탑재하중이라도 기존 질량중심에서 멀리 배치되면 상당한 안정성 변화(Stability Changes)를 발생시킬 수 있다. 따라서 정확한 탑재하중 질량(Payload Mass)과 장착 좌표(Mounting Coordinates)는 기계 설계(Mechanical Design)와 운동 계획(Motion Planning)에 필수적인 입력 정보이다.

탑재하중의 수직 배치(Vertical Payload Placement)는 균형 특성(Balance Characteristics)에 큰 영향을 미친다. 로봇 몸체 위쪽에 높게 장착된 장비는 결합 질량중심을 상승시키고 몸체가 기울어질 때 중력 모멘트(Gravitational Moments)를 증가시킨다. 이러한 구성은 전도 저항(Tipping Resistance)을 감소시키고 가속이나 외부 교란(External Disturbances)의 영향을 증폭시킬 수 있다. 낮은 장착 위치는 일반적으로 기하학적 안정성(Geometric Stability)을 향상시키지만 센서 가시성(Sensor Visibility), 지상고(Ground Clearance), 냉각(Cooling), 장비 접근성(Equipment Accessibility) 요구사항과 충돌할 수 있다.

탑재하중의 종방향 변위(Longitudinal Payload Displacement)는 앞다리와 뒷다리 사이의 수직력 분포(Normal Force Distribution)를 변화시킨다. 전방에 장착된 검사 모듈(Inspection Module)은 전방 지지 접촉(Front Support Contacts)의 하중을 증가시키고 앞다리 관절(Front Joints)의 사용 가능한 토크 여유(Torque Margins)를 감소시킬 수 있다. 후방 장착 장비는 반대 경향을 나타낸다. 이러한 변화는 제동(Braking), 가속(Acceleration), 장애물 등반(Obstacle Climbing), 복구 거동(Recovery Behavior)에 영향을 미친다. 균형 잡힌 배치(Balanced Placement)는 모든 지지 다리에서 활용 가능한 힘 생성 능력(Usable Force Capacity)을 유지하는 데 도움이 된다.

탑재하중의 횡방향 변위(Lateral Payload Displacement)는 로봇의 좌우 사이에 비대칭 하중(Asymmetric Loading)을 발생시킨다. 이러한 비대칭성은 회전(Turning), 측면 보행(Side Stepping), 횡경사면 통과(Cross-Slope Traversal) 중 안정성 여유(Stability Margins)를 감소시킬 수 있다. 제어기(Controller)는 불균등한 지면반력(Ground Reaction Forces)과 수정된 몸체 자세(Modified Body Posture)를 통해 이를 보상해야 할 수 있다. 탑재하중이 몸체 외곽 영역(Body Envelope) 밖으로 돌출되는 경우에는 보행 중 충돌 여유 공간(Collision Clearance)과 기계적 보호(Mechanical Protection)도 고려해야 한다.

탑재하중 질량(Payload Mass)이 증가하면 중력(Gravity)에 대항하여 로봇을 지지하는 데 필요한 지면반력이 증가한다. 동일한 가속도 조건에서도 필요한 합력(Net Force)은 전체 질량(Total Mass)에 비례하여 증가한다. 결과적으로 관절 모터(Joint Motors), 동력전달장치(Transmissions), 구조 부재(Structural Members), 발 접촉부(Foot Contacts)에 더 높은 기계적 부하(Mechanical Demands)가 작용한다. 따라서 탑재하중 용량(Payload Capacity)은 로봇이 정지 상태에서 지탱할 수 있는 최대 질량만으로 평가하지 않고 연속 운용 한계(Continuous Operating Limits)와 동적 하중 조건(Dynamic Loading Conditions)을 기준으로 평가해야 한다.

회전관성(Rotational Inertia)은 탑재하중에 따라 달라지는 또 다른 중요한 특성이다. 결합 질량중심에서 멀리 장착된 장비는 질량이 중간 정도이더라도 피치(Pitch), 롤(Roll), 요(Yaw) 관성을 크게 증가시킬 수 있다. 회전관성이 커지면 일반적으로 동일한 각가속도(Angular Acceleration)를 얻기 위해 더 큰 제어 모멘트(Control Moments)가 필요하다. 이는 회전 응답성(Turning Responsiveness)을 감소시키고 안정화 노력(Stabilization Effort)을 증가시킬 수 있다. 정확한 관성 모델링(Inertia Modeling)은 특히 고속 보행(High-Speed Locomotion)과 빠른 방향 변화(Rapid Orientation Changes)에서 중요하다.

관절 토크(Joint Torque)에 대한 탑재하중 질량의 영향은 자세(Posture), 접촉 형상(Contact Geometry), 명령된 운동(Commanded Motion)에 따라 달라진다. 추가 중량은 특히 다리가 불리한 기계적 지레 조건(Unfavorable Mechanical Leverage)에서 작동할 때 몸체 높이(Body Height)를 유지하는 데 필요한 토크를 증가시킬 수 있다. 가속 중에는 관성 하중(Inertial Loading)이 토크 요구량을 더욱 증가시킨다. 로봇이 정적 탑재하중 요구사항(Static Payload Requirements)을 만족하더라도 동적 기동(Dynamic Maneuvers) 중 구동기 한계(Actuator Limits)를 초과할 수 있다. 따라서 토크 분석(Torque Analysis)은 대표적인 보행 유형(Gaits)과 극한 자세(Extreme Postures)를 포함해야 한다.

탑재하중은 다리의 실현 가능한 작업공간(Feasible Workspace)에도 영향을 미친다. 하중이 증가하면 구조적 처짐(Structural Deflection), 관절 컴플라이언스(Joint Compliance), 몸체 처짐(Body Sag)이 커져 사용 가능한 지상고(Ground Clearance)가 감소할 수 있다. 무거운 장비는 구동기 토크 여유(Actuator Torque Reserves)가 제한적인 경우 허용 가능한 몸체 높이와 입각 구성(Stance Configurations)을 제한할 수 있다. 운동 계획기(Motion Planners)는 발 배치(Foot Placements)와 몸체 궤적(Body Trajectories)을 선택할 때 이러한 변화를 고려해야 한다. 장애물 통과(Obstacle Traversal) 중에는 충분한 기계적 여유 공간(Mechanical Clearance)을 유지하는 것이 필수적이다.

정적 안정성 여유(Static Stability Margins)는 결합 질량중심이 지지다각형(Support Polygon)에 대해 이동할 때 변화한다. 지지 경계(Support Boundary) 근처에 배치된 탑재하중은 전도가 발생하기 전까지 사용할 수 있는 기하학적 여유(Geometric Clearance)를 감소시킬 수 있다. 세 다리 지지(Three-Leg Support) 중에는 지지 영역(Support Region)이 더 작기 때문에 이러한 영향이 더욱 두드러질 수 있다. 따라서 탑재하중 배치는 대칭적인 네 다리 기립 자세(Symmetric Four-Leg Standing Posture)뿐 아니라 예상되는 다양한 접촉 구성(Contact Configurations)에서 평가해야 한다.

동적 안정성(Dynamic Stability)은 질량중심 위치와 운동량(Momentum) 모두에 의존한다. 탑재하중이 있는 사족보행 로봇은 균형을 유지하기 위해 서로 다른 가속도 프로파일(Acceleration Profiles), 제동 거리(Braking Distances), 보정 발걸음 전략(Corrective Stepping Strategies)이 필요할 수 있다. 질량 증가가 모든 안정성 여유를 자동으로 감소시키는 것은 아니지만 필요한 접촉력(Contact Forces)을 증가시키고 구동기 한계를 드러낼 수 있다. 제어기는 사용 가능한 접촉부가 계획된 운동에 필요한 힘과 모멘트를 생성할 수 있는지 평가해야 한다.

탑재하중의 영향은 경사면 통과(Slope Traversal) 중 특히 중요해진다. 경사진 지형(Inclined Terrain)에서는 중력이 결합 질량중심을 통해 작용하여 지지 접촉(Supporting Contacts)에 대한 모멘트를 발생시킨다. 높게 장착되거나 측면으로 치우친 장비는 횡경사면(Cross Slopes)에서 전복 경향(Overturning Tendencies)을 증가시킬 수 있다. 종방향 배치(Longitudinal Placement)는 오르막(Uphill)과 내리막(Downhill) 이동 중 전후 하중 분포에 영향을 미친다. 따라서 안전 경사 한계(Safe Slope Limits)는 대표적인 각 탑재하중 구성에 대해 설정해야 한다.

움직이는 탑재하중(Moving Payloads)은 시간에 따라 변화하는 질량중심 및 관성 특성(Time-Varying CoM and Inertia Properties)을 발생시킨다. 바깥쪽으로 뻗는 로봇 팔(Robotic Arm), 회전하는 센서 마스트(Sensor Mast), 용기 내부에서 이동하는 운반 물질(Transported Material)은 운용 중 균형을 변화시킬 수 있다. 이러한 운동은 로봇 몸체에 반작용 힘(Reaction Forces)과 모멘트(Reaction Moments)를 발생시킬 수도 있다. 제어기는 가능한 경우 탑재하중 운동과 보행을 협조적으로 제어해야 한다. 갑작스러운 변화가 발생하면 속도를 줄이거나 입각 자세(Stance)를 수정하거나 운용을 계속하기 전에 일시적인 안정화(Temporary Stabilization)를 수행해야 할 수 있다.

탑재하중 동역학(Payload Dynamics)은 장착 장비를 추가 강체(Additional Rigid Bodies) 또는 관절형 링크(Articulated Links)로 취급하여 전신 모델링(Whole-Body Modeling)에 포함할 수 있다. 고정 탑재하중(Fixed Payloads)은 갱신된 질량 및 관성 매개변수(Mass and Inertia Parameters)로 표현할 수 있지만 움직이는 장비는 구성 의존 동역학(Configuration-Dependent Dynamics)이 필요하다. 이러한 모델은 더욱 정확한 힘 예측(Force Prediction)과 관절 토크 할당(Joint Torque Allocation)을 지원한다. 모델 복잡도(Model Complexity)는 탑재하중 운동의 중요성과 사용 가능한 계산 자원(Computational Resources)에 맞춰 결정해야 한다.

상태 추정(State Estimation)은 탑재하중으로 인한 로봇 동역학의 변화를 고려해야 한다. 부정확한 질량 또는 질량중심 가정(Mass or CoM Assumptions)은 접촉력 예측(Contact-Force Prediction)과 균형 제어(Balance Control)에 체계적인 오차(Systematic Errors)를 발생시킬 수 있다. 온라인 매개변수 추정(Online Parameter Estimation)은 측정된 운동과 힘으로부터 유효 질량(Effective Mass)이나 질량중심 위치의 변화를 식별할 수 있다. 그러나 접촉 조건이 불확실하면 매개변수 식별(Parameter Identification)의 신뢰성이 저하될 수 있다. 갱신된 추정값이 충분히 검증될 때까지 보수적인 운용 한계(Conservative Operating Limits)를 유지해야 한다.

탑재하중 인식 궤적 계획(Payload-Aware Trajectory Planning)은 현재 하중(Current Load)에 따라 목표 질량중심 운동(Desired CoM Motion), 몸체 높이(Body Height), 가속도(Acceleration), 접촉 시점(Contact Timing)을 조정한다. 무겁거나 높은 위치에 장착된 탑재하중은 더 부드러운 가속도 프로파일(Smoother Acceleration Profiles)과 낮은 회전 속도(Reduced Turning Rates)를 요구할 수 있다. 계획기는 충분한 지지 형상(Support Geometry)을 유지하기 위해 발걸음 위치(Footstep Locations)를 수정할 수도 있다. 이러한 조정은 구동기 용량(Actuator Capacity), 마찰 제약조건(Friction Constraints), 복구 요구사항(Recovery Requirements)을 준수하면서 임무 목표(Mission Objectives)를 유지해야 한다.

탑재하중 질량이 증가하면 지면 접촉 성능(Ground Contact Performance)이 제한 요인이 될 수 있다. 높은 수직 하중(Normal Loading)은 접촉 압력(Contact Pressure)을 변화시키고 유연한 발(Compliant Feet)이나 연약 지형(Soft Terrain)의 변형(Deformation)에 영향을 미칠 수 있다. 사용 가능한 마찰력(Available Friction Force)은 표면 특성(Surface Properties)과 수직 하중에 의존하며, 필요한 접선방향 힘(Required Tangential Forces)도 질량과 가속도에 따라 변화한다. 과도한 하중은 지반 침하(Sinking)나 국부적인 표면 파괴(Local Surface Failure)를 발생시킬 수 있다. 따라서 탑재하중 한계는 모터 성능뿐 아니라 지반 지지력(Terrain Strength)도 고려해야 한다.

추가 탑재하중 질량으로 인해 보행 중 더 많은 기계적 일(Mechanical Work)이 필요하면 일반적으로 에너지 소비(Energy Consumption)가 증가한다. 특히 등반(Climbing)과 반복 가속(Repeated Acceleration) 중에는 관절 토크 요구량(Joint Torque Demands), 전기적 손실(Electrical Losses), 열적 부하(Thermal Loading)가 증가할 수 있다. 이동 거리당 에너지(Energy per Distance)에 미치는 영향은 보행 유형(Gait), 속도(Speed), 지형(Terrain), 제어 전략(Control Strategy)에 따라 달라진다. 탑재하중 인식 에너지 관리(Payload-Aware Energy Management)는 안정성이나 필요한 작업 성능(Task Performance)을 저하시키지 않으면서 운동 프로파일을 조정하여 운용 지속시간(Endurance)을 향상시킬 수 있다.

열적 거동(Thermal Behavior)은 지속적인 탑재하중 운용(Sustained Payload Operation)과 밀접하게 관련되어 있다. 모터 전류(Motor Current)가 증가하면 권선 온도(Winding Temperatures)가 상승할 수 있으며, 반복적인 고토크 기동(High-Torque Maneuvers)은 동력전달장치(Transmissions)와 전력전자장치(Power Electronics)를 가열할 수 있다. 짧은 시험에서 탑재하중을 안전하게 운반한 로봇이라도 연속적인 산업 운용(Continuous Industrial Operation) 중 동일한 성능을 지속하지 못할 수 있다. 탑재하중 적격성 평가(Payload Qualification)에는 현실적인 운용 주기(Duty Cycles), 주변 온도(Ambient Temperatures), 열적 안정화 기간(Thermal Stabilization Periods)이 포함되어야 한다.

탑재하중 장착 지점(Payload Mounting Points)은 정적 및 동적 하중(Static and Dynamic Loads)을 로봇 섀시(Robot Chassis)에 전달하므로 구조적 건전성(Structural Integrity)도 고려해야 한다. 반복적인 충격(Repeated Impacts), 진동(Vibration), 급격한 기동(Abrupt Maneuvers)은 브래킷(Brackets), 체결부(Fasteners), 지지 구조물(Supporting Structures)에 피로 응력(Fatigue Stresses)을 발생시킬 수 있다. 유연한 장착 시스템(Flexible Mounting Systems)은 센서 측정값(Sensor Measurements)과 제어 정확도(Control Accuracy)에 영향을 미치는 진동(Oscillations)을 유발할 수 있다. 기계적 검증(Mechanical Validation)에서는 강성(Stiffness), 공진(Resonance), 체결 신뢰성(Fastening Reliability), 환경 내구성(Environmental Durability)을 평가해야 한다.

탑재하중 구성(Payload Configuration)은 교란 복구 능력(Disturbance Recovery Capability)에 영향을 미친다. 높게 장착되거나 중심에서 벗어난 장비(Elevated or Offset Equipment)를 운반하는 로봇은 외부 충격(External Push) 이후 더 큰 보정 접촉 모멘트(Corrective Contact Moments)가 필요할 수 있다. 제한된 토크 여유(Torque Reserves)나 불리한 지지 형상(Unfavorable Support Geometry)은 복구 가능한 상태 집합(Set of Recoverable States)을 축소할 수 있다. 복구 제어기(Recovery Controllers)는 발걸음(Stepping), 몸체 낮추기(Lowering the Body), 명령 운동 감소(Reducing Commanded Motion)를 우선시해야 할 수 있다. 교란 시험(Disturbance Testing)에는 여러 힘 방향(Force Directions)과 대표적인 하중 조건(Loading Conditions)을 포함해야 한다.

탑재하중 용량(Payload Capacity)은 단일 최대 중량(Maximum Weight)이 아니라 운용 범위(Operating Envelope)로 표현해야 한다. 관련 변수에는 탑재하중 질량(Payload Mass), 장착 위치(Mounting Location), 질량중심 높이(CoM Height), 관성(Inertia), 보행 속도(Gait Speed), 지형 경사(Terrain Slope), 허용 가속도(Allowable Acceleration)가 포함된다. 저속 실내 검사(Slow Indoor Inspection)에 적합한 구성이 고속 실외 주행(Rapid Outdoor Traversal)에는 적합하지 않을 수 있다. 명확한 운용 한계(Explicit Operating Limits)를 설정하면 계획기와 상위 감독 제어기(Supervisory Controllers)가 검증된 기계적 성능(Mechanical Capabilities) 및 안정성 성능(Stability Capabilities)에 부합하는 동작을 선택할 수 있다.

시뮬레이션(Simulation)은 실제 시험(Physical Testing) 전에 탑재하중의 영향을 검토할 수 있는 효율적인 방법을 제공한다. 엔지니어는 질량(Mass), 질량중심 오프셋(CoM Offset), 관성(Inertia), 탑재하중 운동(Payload Movement)을 변화시키면서 접촉력(Contact Forces), 관절 토크(Joint Torques), 몸체 운동(Body Motion), 안정성 여유(Stability Margins)를 관찰할 수 있다. 매개변수 스윕(Parameter Sweeps)은 전도(Tipping), 미끄러짐(Slipping), 구동기 한계(Actuator Limits)에 접근하는 조합을 식별하는 데 도움이 된다. 구조적 컴플라이언스(Structural Compliance)와 접촉 불확실성(Contact Uncertainty)이 실제 성능에 상당한 영향을 미칠 수 있으므로 시뮬레이션 예측값(Simulation Predictions)을 측정된 거동(Measured Behavior)과 비교해야 한다.

실험적 검증(Experimental Validation)은 탑재하중이 없는 기준 측정(Unloaded Baseline Measurements)에서 시작하여 대표적인 탑재하중 구성(Representative Payload Configurations)으로 점진적으로 확대해야 한다. 시험에는 기립(Standing), 보행(Walking), 회전(Turning), 경사면 통과(Slope Traversal), 가속(Acceleration), 제어된 외부 교란(Controlled Disturbances)이 포함되어야 한다. 질량중심 추정값(CoM Estimates), 접촉 하중(Contact Loading), 관절 토크 사용률(Joint Torque Utilization), 에너지 소비(Energy Consumption), 복구 성능(Recovery Performance)을 기록해야 한다. 신뢰성 높은 여유 한계(Reliable Margins)를 설정하고 체계적인 탑재하중 영향(Systematic Payload Effects)을 측정 변동성(Measurement Variability)과 구분하려면 반복 시험(Repeated Trials)이 필요하다.

궁극적으로 탑재하중 영향(Payload Effects)은 질량 분포(Mass Distribution), 기계 설계(Mechanical Design), 동적 안정성(Dynamic Stability), 제어 성능(Control Performance)을 연결한다. 신뢰성 높은 사족보행 로봇 운용(Reliable Quadruped Operation)을 위해서는 장비를 물리적으로 운반할 수 있는지만 확인하는 것으로 충분하지 않다. 탑재하중 인식 모델링(Payload-Aware Modeling), 궤적 계획(Trajectory Planning), 접촉력 제어(Contact-Force Control), 열적 평가(Thermal Assessment), 실험적 검증(Experimental Validation)이 통합적으로 수행되어야 한다. 이러한 접근법은 안전한 적재 한계(Safe Loading Limits)를 설정하고 신뢰성 높은 산업용 검사(Industrial Inspection), 조작(Manipulation), 물자 운송(Material Transport)을 지원한다.

## 05.10 Industrial Examples

![](images/image10.png){width="7.268055555555556in" height="7.268055555555556in"}

산업용 사족보행 로봇(Industrial Quadruped Robots)은 안정성(Stability)이 임무 신뢰성(Mission Reliability)에 직접적인 영향을 미치는 환경에서 질량중심(Center of Mass, CoM) 모델링, 궤적 계획(Trajectory Planning), 균형 제어(Balance Control)의 실질적인 중요성을 보여준다. 적용 분야에는 산업 시설 검사(Industrial Inspection), 건설 현장 모니터링(Construction Monitoring), 물류(Logistics), 에너지 인프라(Energy Infrastructure), 위험 지역 평가(Hazardous-Area Assessment)가 포함된다. 각 응용 분야는 질량중심 거동과 제어 성능에 영향을 미치는 서로 다른 탑재하중 구성(Payload Configurations), 지형 조건(Terrain Conditions), 이동 요구사항(Movement Requirements)을 가진다.

산업 시설 검사(Industrial Facility Inspection)에서 사족보행 로봇은 카메라(Cameras), 열화상 센서(Thermal Sensors), 라이다(LiDAR), 통신 장비(Communication Equipment)를 탑재하는 경우가 많다. 이러한 구성요소는 로봇의 질량 분포(Mass Distribution)를 변화시키고 결합 질량중심(Combined CoM)을 기존 위치보다 높일 수 있다. 보행 중 제어기(Controller)는 추가적인 중력 하중(Gravitational Loading)과 관성 하중(Inertial Loading)을 보상해야 한다. 신중한 탑재하중 배치(Payload Placement)와 갱신된 동역학 매개변수(Dynamic Parameters)는 센서 가시성(Sensor Visibility)과 검사 범위(Inspection Coverage)를 유지하면서 안정적인 보행(Stable Locomotion)을 지원한다.

공장에서 운용되는 검사 로봇(Inspection Robots)은 좁은 복도(Narrow Corridors), 케이블 트레이(Cable Trays), 바닥 단차(Floor Transitions), 임시 장애물(Temporary Obstacles)을 자주 마주한다. 질량중심 궤적 계획(CoM Trajectory Planning)은 제한된 공간(Confined Spaces)에서 안정성을 유지하도록 몸체 운동(Body Movement)과 발 배치(Foot Placement)를 조정해야 한다. 저속 보행(Slow Walking)은 각 발을 들어 올리기 전에 의도적인 하중 이동(Weight Transfer)을 가능하게 한다. 그러나 불규칙한 접촉 형상(Uneven Contact Geometry)과 제한된 발 디딤 위치(Limited Foothold Options)는 추가적인 안정성 여유(Stability Margins)와 보수적인 가속도 한계(Conservative Acceleration Limits)를 요구할 수 있다.

건설 현장용 사족보행 로봇(Construction-Site Quadrupeds)은 자갈(Gravel), 느슨한 토양(Loose Soil), 잔해(Rubble), 미완성 바닥(Unfinished Floors), 불규칙한 높이 변화(Irregular Elevation Changes)를 경험한다. 이러한 표면은 불확실한 접촉력(Uncertain Contact Forces)과 예측하기 어려운 지지 조건(Unpredictable Support Conditions)을 발생시킨다. 지형 인식 질량중심 제어기(Terrain-Aware CoM Controller)는 추정된 지반 특성(Estimated Ground Properties)에 따라 몸체 높이(Body Height), 하중 분포(Loading Distribution), 가속도(Acceleration)를 조정해야 한다. 보수적인 힘 여유(Conservative Force Reserve)를 유지하면 미끄러짐(Slipping), 예상하지 못한 지반 침하(Unexpected Settlement), 부분적인 지지 손실(Partial Loss of Support)에 대응하는 데 도움이 된다.

3차원 스캐닝 시스템(Three-Dimensional Scanning System)을 탑재한 사족보행 로봇은 질량중심 안정성과 측정 정확도(Measurement Accuracy) 사이의 관계를 보여준다. 몸체 진동(Body Oscillation)은 라이다 스캔(LiDAR Scans)이나 사진측량(Photogrammetric Measurements)에 운동 왜곡(Motion Distortion)을 발생시킬 수 있다. 제어기는 데이터 획득(Data Acquisition) 중 불필요한 피치(Pitch), 롤(Roll), 수직 운동(Vertical Movement)을 최소화해야 한다. 안정적인 기립 구성(Stable Standing Configurations)과 신중하게 계획된 운동 궤적(Motion Trajectories)은 측정 반복성(Measurement Repeatability)을 향상시키고 광범위한 운동 보정(Motion Compensation)의 필요성을 줄인다.

에너지 인프라 검사(Energy Infrastructure Inspection)에서 로봇은 금속 보행로(Metal Walkways), 경사로(Ramps), 격자형 플랫폼(Grated Platforms), 실외 접근 경로(Outdoor Access Paths)를 통과할 수 있다. 이러한 환경에서는 마찰(Friction), 표면 컴플라이언스(Surface Compliance), 지지 형상(Support Geometry)이 변화한다. 질량중심 제어는 각 발에서 사용 가능한 접지력(Traction)에 맞춰 접촉력 할당(Contact-Force Allocation)을 조정해야 한다. 기하학적 질량중심 투영점(Geometric CoM Projection)이 지지 영역(Support Region) 내부에 있더라도 과도한 가속이나 급격한 회전(Aggressive Turning)은 미끄러짐을 발생시킬 수 있다.

배관 및 정유 시설 검사(Pipeline and Refinery Inspection)에서는 사족보행 로봇이 밸브(Valves), 지지 구조물(Support Structures), 밀집 설치된 장비(Densely Installed Equipment) 주변을 이동해야 할 수 있다. 로봇은 몸체를 낮추거나 제한된 공간에서 회전하거나 작은 장애물을 넘어야 할 수 있다. 이러한 기동(Maneuvers)은 질량중심 위치와 지지 접촉(Supporting Contacts) 사이의 관계를 변화시킨다. 전신 제어(Whole-Body Control)는 충돌 제약조건(Collision Constraints)과 구동기 제약조건(Actuator Constraints)을 준수하면서 몸체 자세(Body Posture), 관절 구성(Joint Configuration), 접촉력(Contact Forces)을 조정해야 한다.

산업용 계단 등반(Industrial Stair Climbing)은 질량중심 궤적 계획이 변화하는 지지 높이(Support Elevations)와 어떻게 상호작용하는지를 보여준다. 앞발과 뒷발이 서로 다른 계단에 위치하면 지지 형상은 3차원(Three-Dimensional)이 되고 몸체에는 변화하는 중력 모멘트(Gravitational Moments)가 작용한다. 제어기는 실현 가능한 관절 구성(Feasible Joint Configurations)과 충분한 마찰(Friction)을 유지하면서 질량중심 운동을 조절해야 한다. 잘못된 하중 이동(Incorrect Weight Transfer)은 개별 다리에 과도한 하중을 발생시키거나 접촉 전환(Contact Transitions) 중 복구 능력(Recovery Capability)을 감소시킬 수 있다.

도구나 물자를 운반하는 물류창고용 사족보행 로봇(Warehouse Quadrupeds)은 탑재하중에 따른 균형과 에너지 소비(Energy Consumption)의 변화를 경험한다. 중앙에 장착된 하중(Centrally Mounted Load)은 섀시(Chassis)의 전방이나 후방에 배치된 장비와 일반적으로 다른 응답을 나타낸다. 탑재하중 인식 제어(Payload-Aware Control)는 실현 가능한 접촉력을 유지하기 위해 가속, 제동(Braking), 회전 명령(Turning Commands)을 조정한다. 운용 한계(Operating Limits)는 탑재하중 질량(Payload Mass), 장착 위치(Mounting Position), 이동 속도(Travel Speed), 예상 바닥 조건(Expected Floor Conditions)을 고려해야 한다.

로봇 조작(Robotic Manipulation)은 사족보행 로봇이 관절형 로봇 팔(Articulated Arm)을 탑재할 때 추가적인 복잡성을 발생시킨다. 로봇 팔을 뻗으면 결합 질량중심이 이동하고 회전관성(Rotational Inertia)이 변화하며, 물체를 취급하는 과정에서 몸체에 반작용 힘(Reaction Forces)이 발생한다. 협조적 전신 제어(Coordinated Whole-Body Control)는 다리 하중 분배(Leg Loading)와 자세 조정(Posture Adjustment)을 통해 이를 보상할 수 있다. 조작 작업(Manipulation Tasks)은 예상하지 못한 교란에 대응할 충분한 지지 여유(Support Reserves)와 구동기 여유(Actuator Reserves)를 유지하는 구성 내에서 수행되어야 한다.

밸브 조작(Valve Operation)이나 장비 상호작용(Equipment Interaction) 중에는 발이 정지 상태를 유지하더라도 외부 접촉력(External Contact Forces)이 로봇의 균형을 변화시킬 수 있다. 뻑뻑한 밸브(Stiff Valve)를 돌리거나 기계 장비를 밀면 지면 접촉(Ground Contacts)을 통해 지지해야 하는 반작용 힘과 모멘트(Reaction Forces and Moments)가 발생한다. 제어기는 이러한 상호작용을 예측하고 접촉력을 적절하게 분배해야 한다. 안정적인 조작(Stable Manipulation)을 위해서는 로봇 팔 운동(Arm Motion), 도구 작용력(Tool Forces), 몸체 자세(Body Posture)의 복합적인 영향을 평가해야 한다.

비상 대응 사족보행 로봇(Emergency-Response Quadrupeds)은 지형 정보(Terrain Information)가 불완전하고 접촉 조건(Contact Conditions)이 예기치 않게 변화하는 손상된 시설(Damaged Facilities)에서 운용될 수 있다. 느슨한 잔해(Loose Debris), 파손된 계단(Damaged Stairs), 불안정한 표면(Unstable Surfaces)은 계획된 발 디딤 위치(Planned Footholds)를 무효화할 수 있다. 질량중심 제어는 신속한 교란 억제(Rapid Disturbance Rejection)와 보수적인 복구 동작(Conservative Recovery Behavior)을 지원해야 한다. 신뢰성 높은 접촉을 유지할 수 없는 경우에는 원래 임무를 계속하는 것보다 속도를 줄이거나 입각 자세(Stance)를 수정하거나 후퇴(Retreating)하는 것이 더 안전할 수 있다.

실외 보안 및 경계 순찰 로봇(Outdoor Security and Perimeter Inspection Robots)은 경사면(Slopes), 연석(Curbs), 배수로(Drainage Channels), 변화하는 기상 조건(Changing Weather Conditions)을 경험한다. 젖은 표면(Wet Surfaces)은 예측 가능한 접지력(Predictable Traction)을 감소시키고, 횡경사면(Cross Slopes)은 비대칭 중력 하중(Asymmetric Gravitational Loading)을 발생시킨다. 질량중심 궤적 계획은 지형 경사(Terrain Inclination)와 사용 가능한 마찰(Available Friction)을 고려해야 한다. 동적 안정성 지표(Dynamic Stability Metrics)와 접촉력 사용률(Contact-Force Utilization)은 로봇이 감속하거나 대체 경로(Alternative Path)를 선택해야 하는 시점을 결정하는 데 유용한 정보를 제공한다.

농업 및 환경 모니터링(Agricultural and Environmental Monitoring) 응용 분야에서는 사족보행 로봇이 연약 토양(Soft Soil), 식생(Vegetation), 불규칙한 지면(Uneven Ground)에 노출된다. 발 침투(Foot Penetration)와 표면 변형(Surface Deformation)은 유효 접촉 높이(Effective Contact Height)와 지지 형상(Support Geometry)을 변화시킬 수 있다. 제어기는 의도된 보행(Intended Locomotion)으로 발생한 몸체 운동과 예상하지 못한 지반 침하(Unexpected Ground Settlement)로 발생한 운동을 구분해야 한다. 적응형 자세 제어(Adaptive Posture Control)와 보수적인 하중 분배(Conservative Loading)는 안정성을 향상시킬 수 있지만 심각한 지형 변형(Severe Terrain Deformation)은 경로나 보행 유형(Gait)의 변경을 요구할 수 있다.

산업 시설 검사(Industrial Inspection)에서는 로봇이 지정된 위치에서 정지하여 정밀 측정(Precise Measurements)을 수행해야 하는 경우가 있다. 이러한 상황에서 질량중심 제어는 낮은 진동(Low Vibration), 안정적인 몸체 방향(Stable Body Orientation), 반복 가능한 센서 위치 설정(Repeatable Sensor Positioning)을 우선시해야 한다. 접촉력 분배(Contact-Force Distribution)는 불필요한 몸체 운동을 최소화하도록 조정할 수 있다. 측정 안정성(Measurement Stability)은 질량중심 추종 오차(CoM Tracking Error), 각변위(Angular Displacement), 정착 시간(Settling Time), 센서별 정확도 요구사항(Sensor-Specific Accuracy Requirements)을 이용하여 평가해야 한다.

검사 지점 사이의 동적 이동(Dynamic Traversal)은 정지 측정(Stationary Measurement)과 서로 다른 제어 우선순위(Control Priorities)를 가진다. 이동 중 로봇은 속도(Speed), 에너지 효율(Energy Efficiency), 교란 복구(Disturbance Recovery)를 중시할 수 있다. 측정 목표 지점(Measurement Target)에 가까워지면 더 느린 운동과 정밀 자세 조절(Precise Posture Regulation)로 전환할 수 있다. 이러한 운용 모드(Operating Modes) 사이의 부드러운 전환(Smooth Transitions)은 급격한 접촉력 변화(Abrupt Contact-Force Changes)를 줄이고 보행 신뢰성(Locomotion Reliability)과 데이터 품질(Data Quality)을 모두 향상시킨다.

배터리 배치(Battery Placement)는 에너지 저장 장치(Energy Storage)가 로봇 질량의 상당 부분을 차지하므로 또 다른 산업용 설계 사례가 된다. 배터리를 기존 질량중심 근처에 배치하면 바람직하지 않은 질량 오프셋(Mass Offsets)을 줄이고 균형 제어를 단순화할 수 있다. 그러나 유지보수 접근성(Maintenance Access), 열 관리(Thermal Management), 구조적 패키징(Structural Packaging)이 배치에 제약을 줄 수 있다. 설계 최적화(Design Optimization)는 정비성(Serviceability), 환경 보호(Environmental Protection), 기계적 신뢰성(Mechanical Reliability)과 함께 질량 분포를 평가해야 한다.

산업용 탑재하중 모듈(Industrial Payload Modules)은 임무 사이에 교체되는 경우가 많아 서로 다른 질량중심 및 관성 구성(CoM and Inertia Configurations)을 형성한다. 열화상 검사 모듈(Thermal Inspection Module), 스캐닝 탑재장치(Scanning Payload), 조작 장비(Manipulation Package)는 각각 다른 운동 한계(Motion Limits)를 요구할 수 있다. 구성 관리(Configuration Management)는 승인된 각 탑재하중을 검증된 질량 특성(Validated Mass Properties) 및 운용 제약조건(Operating Constraints)과 연결해야 한다. 이를 통해 제어기는 단일 기준 로봇 모델(Nominal Robot Model)에 의존하지 않고 적절한 매개변수를 선택할 수 있다.

현장 운용(Field Operation) 중 균형 모니터링(Balance Monitoring)은 로봇이 검증된 운용 범위(Validated Operating Envelope) 내에 있는지에 관한 정보를 제공한다. 유용한 지표에는 질량중심 추종 오차, 몸체 방향 편차(Body Orientation Deviation), 마찰 사용률(Friction Utilization), 관절 토크 여유(Joint Torque Reserve), 교란 복구 성능(Disturbance Recovery Performance)이 포함된다. 이러한 지표가 지속적으로 증가하면 탑재하중 변화(Payload Changes), 접지력 저하(Degraded Traction), 기계적 문제(Mechanical Problems)를 나타낼 수 있다. 모니터링은 운용 의사결정(Operational Decisions)을 지원하지만 독립적인 안전 제약조건(Independent Safety Constraints)을 대체해서는 안 된다.

시뮬레이션 기반 산업 사례 연구(Simulation-Based Industrial Case Studies)는 동일한 로봇 플랫폼(Robot Platform)을 대표적인 임무에서 비교할 수 있도록 한다. 유용한 평가에는 무부하 실내 검사(Unloaded Indoor Inspection), 높은 위치의 센서 운용(Elevated Sensor Operation), 하중을 탑재한 경사면 통과(Loaded Slope Traversal), 외력 하의 조작(Manipulation Under External Forces)이 포함될 수 있다. 각 시나리오에서는 질량중심 운동, 접촉력, 관절 토크, 에너지 소비, 안정성 여유를 기록해야 한다. 통제된 비교(Controlled Comparisons)는 어떤 기계적 또는 제어적 개선(Mechanical or Control Modifications)이 의미 있는 성능 향상을 제공하는지 식별하는 데 도움이 된다.

물리적 검증(Physical Validation)은 실험실 보행 시험(Laboratory Walking Tests)에만 의존하지 않고 중요한 산업 환경 조건(Industrial Conditions)을 재현해야 한다. 대표적인 탑재하중(Representative Payloads), 경사로(Ramps), 장애물(Obstacles), 표면 재료(Surface Materials), 교란 조건(Disturbance Conditions)을 포함해야 한다. 시험은 보수적인 운용(Conservative Operation)에서 시작하여 검증된 성능 한계(Validated Performance Limits)까지 점진적으로 진행해야 한다. 반복 측정(Repeated Measurements)은 변동성(Variability)을 확인하고 실제 안정성 개선(Genuine Stability Improvements)을 우연히 유리하게 나타난 개별 시험 결과(Favorable Individual Trials)와 구분하는 데 도움이 된다.

산업 현장 배치(Industrial Deployment)에서는 고장 처리(Fault Handling)와 안전 복구(Safe Recovery)에도 주의를 기울여야 한다. 센서 고장(Sensor Failures), 구동기 성능 저하(Actuator Degradation), 예상하지 못한 접촉 손실(Unexpected Contact Loss), 탑재하중 이동(Payload Movement)은 질량중심 제어기가 사용하는 가정(Assumptions)을 무효화할 수 있다. 상위 감독 시스템(Supervisory Systems)은 중대한 편차(Critical Deviations)를 감지하고 제어된 정지(Controlled Stopping), 자세 조정(Posture Adjustment), 복구 동작(Recovery Actions)을 시작해야 한다. 안전한 동작(Safe Behavior)은 남아 있는 구동기 및 접촉 능력(Remaining Actuator and Contact Capabilities) 내에서 실현 가능해야 한다.

이러한 산업 사례(Industrial Examples)는 질량중심 공학(CoM Engineering)이 단순히 기하학적 질량중심(Geometric Mass Center)을 계산하는 데 국한되지 않음을 보여준다. 이는 기계적 패키징(Mechanical Packaging), 탑재하중 모델링(Payload Modeling), 지형 상호작용(Terrain Interaction), 궤적 생성(Trajectory Generation), 접촉력 최적화(Contact-Force Optimization), 상태 추정(State Estimation), 실험적 검증(Experimental Validation)을 통합한다. 신뢰성 높은 사족보행 로봇 배치(Reliable Quadruped Deployment)는 이러한 능력을 구체적인 임무 조건(Specific Mission Conditions)에 맞추는 데 달려 있다. 잘 설계된 시스템(Well-Designed System)은 충분한 균형 여유(Balance Margins)와 복구 여유(Recovery Margins)를 유지하면서 반복 가능한 산업 운용 성능(Repeatable Industrial Performance)을 제공한다.
