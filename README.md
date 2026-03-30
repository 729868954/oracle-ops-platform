· 多实例数据库纳管（实例信息维护、连接测试）
· SQL 在线执行（查询结果展示、执行记录留存）
· SSH 远程命令执行（RMAN、expdp/impdp 等）
· 长任务实时输出展示（流式输出回传）
· 基础审计记录（执行人、目标实例、SQL/命令、执行状态）
· 可扩展的任务调度框架（预留定时巡检/备份能力）

技术架构：
· Backend：Python 3.10 + FastAPI
· Frontend：HTML + JavaScript + Vue（部分模块）
· Database：Oracle Database（通过 oracledb thin 连接）
· Remote Exec：Paramiko SSH
· Deploy：Nginx + Uvicorn

运行原理（简要）
SQL 类操作：Web Server 通过 oracledb thin 模式直接连接 Oracle 执行 SQL
运维类操作：Web Server 通过 SSH 登录数据库服务器执行 RMAN/expdp/impdp 等命令，并实时回传输出结果

- **功能模块**

_1. 数据库资产纳管_
 · 新增/编辑数据库实例信息
 · 服务名/实例名管理
 · 连接测试
<img width="1275" height="402" alt="Image" src="https://github.com/user-attachments/assets/0ab8cdc8-061a-4cb6-b592-8e3d83a0f84e" />
<img width="549" height="451" alt="Image" src="https://github.com/user-attachments/assets/ea01d9d8-2ce4-4148-b6ff-c94d2c84bcba" />

_2.远程运维执行（SSH）_
 · RMAN 备份/恢复
<img width="1140" height="583" alt="Image" src="https://github.com/user-attachments/assets/10787ecd-1b2c-4413-8370-3b635232f2f0" />
 · expdp/impdp 数据导入导出
 · 执行日志记录与结果回传
 · 实时输出展示
<img width="1092" height="510" alt="Image" src="https://github.com/user-attachments/assets/86909394-0c9d-4a10-9161-b9e66a650a74" />

_3.审计与日志_
 ·  操作记录落库
 ·  任务状态追踪（running/success/failed）
<img width="1176" height="617" alt="Image" src="https://github.com/user-attachments/assets/cddee538-b835-412f-9788-f9f2f9e8190e" />

_5.网站用户权限和角色权限_
· 支持对登录的用户实现权限管理
<img width="1157" height="484" alt="Image" src="https://github.com/user-attachments/assets/29f197cc-9b55-49b2-b884-7be264b68c1c" />
<img width="1039" height="581" alt="Image" src="https://github.com/user-attachments/assets/f56df0f8-d41f-4e62-bd47-80c227d8c21e" />

_4.表空间的管理_
· 查询，创建，修改，加文件，迁移，状态修改
<img width="1095" height="491" alt="Image" src="https://github.com/user-attachments/assets/5ae4939e-b64f-4eff-ade8-28e59c1b428d" />

_5.oralce用户管理_
· 创建，密码修改，锁定/解锁，配额，权限，删除，详细信息
<img width="1030" height="571" alt="Image" src="https://github.com/user-attachments/assets/c0dca0ca-ea32-4923-a3b8-96cf39ddc592" />

_6.统计信息收集/删除_
· 用户，表，索引，列
<img width="917" height="495" alt="Image" src="https://github.com/user-attachments/assets/49992ca9-5e54-4f2a-8219-24f6a6226a13" />

_7.实例监控_
<img width="1106" height="565" alt="Image" src="https://github.com/user-attachments/assets/e37ae948-a723-4a7b-b368-00c4bbb1b2fd" />
<img width="1170" height="571" alt="Image" src="https://github.com/user-attachments/assets/ee360b34-3b99-4314-8695-c496b17478e2" />

8.时间有限，目前先写这么多，网站还在继续优化中
