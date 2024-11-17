1,hci数据格式
0x1234
内存的基本单位是字节，所以本质是字节在内存的排列顺序不同。
小端模式：0x34 0x12 低位在前
大端模式：0x12 0x34 高位在前

HCI command  最大长度为258B
![image](https://github.com/user-attachments/assets/038d0fe2-5d5a-4e8a-a13e-25b12953b91d)

opcode:每个命令都有自己的opcode
OCF: 组内一个特定编号的概念
OGF: 组的概念
1组：1，2，3，4...
2组：1,2,3,4...
ex：
link control commands:OGF = 1
link policy commands: OGF = 2
详细参数corev5.3 host controller interface 章节
OGF = 0X3F  vsc：厂商自定义的commands

HCI ACL
发给上层的数据
![image](https://github.com/user-attachments/assets/c7668529-47ba-4bde-bc53-ff774846ad10)
handle:12bit  无论是主动发还是被动接受，都有一个connection handle，后续所有数据都是该handle
![image](https://github.com/user-attachments/assets/94ce32c6-1b66-4e20-9d99-3b0c282cc22b)

PB FLAG:用于分包