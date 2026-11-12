# PitWall Telemetry System
This is Yaron Li's graduation project. 

I've been loving to watch Formula 1 racing, but the related techniques are too complicated and cutting-edge to implement as a undergraduate. So I prepared to focuse on **Karts**, implementing a **pit-wall telemetry**. The beginning-level racing cars like karts commonly have no telemetry systems but they're important to drivers and engineers to manipulate the karts or improve the performance. Telemetry is really significant to push to the limit.

## Idea of the Design


## IoT System Architecture
### 1. Perceive Layer

### 2. Network Layer

### 3. Application Layer

## Summary



# 小型竞技赛车状态感知与无线遥测系统设计与实现
这是李亚伦的毕业设计项目.

个⼈ ⽐较喜欢F1赛⻋, 但其相关技术太过前沿且门槛⾼, 所以准备从**卡丁⻋**出发, 做⼀个**数据遥测系统**. 在现实生活中, 卡丁车这种入门级的赛车通常没有健全的遥测系统, 所以想设计这个系统来做到毫秒级高频数据遥测. 现实中这种遥测数据是很有必要性的, 因为真正的卡丁车手或工程师都需要以遥测数据为基准来调教车辆/ 优化车手表现, 并以此提升赛道成绩或使车手更加贴近极限.

## 设计理念
因为赛车运动特性, 其非常依赖系统的高频感知和硬实时特性, 对Jitter宽容度很⼩, 刚好符合我对这个硬实时低延迟系统的设计理念. 因为卡丁车在过弯时有极其高频的加速度变化与车手微操作等, 所以系统设计必须贯彻压低延迟和消灭抖动的目的. 

该系统的工作流程: 车载传感器与MCU高频采集实时数据(如加速度, 转向角, 胎温等), 通过无线通信传给上位机, 在上位机端做数据分析, 实时解析赛车的受力情况, 在GUI中展示G-G摩擦圆, 速度/加速度曲线等

## 物联网系统架构
### 1. 感知层

这一层部署在**卡丁车车载端（On-board ECU）**，负责在机械振动与瞬态高频操作下，以零抖动的确定性时间基准完成物理信号采集。

MCU: 用STM32F10x系列MCU作为车载ECU. 
传感器: SPI协议的六轴加速度传感器监测车身所承受加速度. 用电位器监测刹车/油门开度. 用磁角度传感器来检测方向盘转动角度. 用红外温度传感器检测胎温, 霍尔效应轮速传感器分别测前轮和后轮的速度判断轮胎是否处于打滑状态…

设计理念是保证实时性, 减少抖动:
1. 用DMA代替MCU的内存访问, 由TRGO而不是CPU中断触发, 这样有效消灭延迟和抖动
2. 用SPSC: 单一生产/消费者无锁队列, 读和写分别使用单独的指针, 使得读写解耦. 这样不需要使用Mutex互斥锁, 避开了延迟抖动和读写冲突

### 2. 网络层

这一层负责把车载ECU的高频数据在不可靠/非确定性的无线信道中传输给应用层. 同时尽量避免延迟和抖动.

**车载发射端**：STM32, NRF24L01+ 射频模块(车载端，TX 模式). 
**地面接收网关**：另一块 STM32, NRF24L01+, 常开接收(RX 模式), 通过 USB-UART 桥接直连 PC。

没有采用BLE或者ZigBee这样的协议, 因为其并不是专为低延迟确定性设计, 所以采用私有协议的NRF24L01+, 避免了握手等造成的延迟. 同时可以避免通信协议业务代码对MCU的算力要求. 

### 3. 应用层
在上位机接通PC进行数据实时分析, 并设计GUI展示数据

## 总结