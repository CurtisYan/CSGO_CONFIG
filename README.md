cfg是游戏全局cfg，730是个人用户cfg

放入 steamapps\common\Counter-Strike Global Offensive\game\csgo\cfg 目录中

steamapps路径不知道的话，请在steam右键CSGO -> 属性 -> 已安装文件 -> 浏览... -> csgo -> cfg

使用控制台命令 "exec paotu" 载入文件跑图指令

### 控制台跑图指令

**/** 号开启：踢 Bot、无限钱/弹药、显示轨迹、全图买、死亡复活、复活无敌时间为 0

* **,** 变蝴蝶刀
* **CAPSLOCK** （大写键）飞天
* **J** ：重复上一次道具
* **k** ：消除所有投掷物和停止声音
* **P** ：在你的准星位置生成一个 Bot
<small>丢刀后，对准地面按 **,** 切换为蝴蝶刀， **F3** 开启飞行</small>

指令：

bind "CAPSLOCK" "noclip";
bind "p" "bot_place 1";
bind "," "subclass_create 515;give weapon_molotov;give weapon_smokegrenade;give weapon_flashbang;";
bind "j" "sv_rethrow_last_grenade";
bind "k" "ent_fire smokegrenade_projectile kill;ent_fire flashbang_projectile kill;ent_fire hegrenade_projectile kill;ent_fire decoy_projectile kill;ent_fire inferno kill;";
bind "/" "sv_cheats 1;bot_kick;ammo_grenade_limit_total 50;ammo_grenade_limit_default 2;mp_maxmoney 99999;mp_startmoney 99999;mp_ignore_round_win_conditions 1;mp_freezetime 0;mp_buy_anywhere 1;mp_buytime 99999;sv_grenade_trajectory 1;sv_grenade_trajectory_prac_pipreview 1;sv_infinite_ammo 1;bot_stop 1;mp_drop_knife_enable 1;sv_regeneration_force_on 1;mp_respawn_on_death_ct 1;mp_respawn_on_death_t 1;mp_respawn_immunitytime 0;mp_restartgame 1;";
