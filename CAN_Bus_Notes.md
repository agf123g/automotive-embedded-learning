CAN总线学习笔记 | 汽车电子入门

为什么汽车用CAN总线？
抗干扰强：差分信号传输，适应汽车电磁复杂环境（对比UART易受干扰）
多主架构：ECU平等通信，无主从依赖（对比I2C需主设备）
错误检测：CRC校验+ACK机制，满足功能安全（ISO 26262基础）
成本低：仅需2根线（CAN_H/CAN_L），减少线束重量

核心机制（用STM32理解）
c
伪代码：STM32 HAL库发送CAN帧
CAN_TxHeaderTypeDef txHeader;
txHeader.StdId = 0x100;      // 标识符（BMS常用0x100-0x1FF）
txHeader.RTR = CAN_RTR_DATA; // 数据帧
txHeader.IDE = CAN_ID_STD;   // 标准帧
txHeader.DLC = 8;            // 8字节数据（BMS常用）
HAL_CAN_AddTxMessage(&hcan, &txHeader, data, &TxMailbox);
