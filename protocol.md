# 资料协议

observations.ndjson 每行一条观测，seq 是连续的回放序号，at 是协议约定单位下的事件时间，device 是来源，kind 指明观测类型。ref 或 refs 只在类型约定给出时用来关联记录。除明示的设备独立时钟外，时间都按场地共同时间处理。

GET /observations?after=0&limit=16 返回游标之后的原始消息。GET /policy 读取现场设备与用途约定。POST /intents 收到包含 device、id、action 的结构时返回待交设备的传输凭据，实际作用另由设备观测确认。回放在进程关停时结束，不改输入资料。

attach 的 epoch 标识本次笔与板会话。points 里每点为 [seq,实际毫秒,x,y,pressure]，可按旧设备会话离线补交。down 与 up 带 session、epoch 和实际时钟。calibrate 改变之后点位的旋转及有效区，坐标在能力表范围内，顺时针旋转后归一到 [0,1]。display 的 applied 是实际投影时刻，received 只确认收到。publish 标记被真实引用的页和笔迹来源。缺失的原始位置或非法点不能填作连续笔迹。
