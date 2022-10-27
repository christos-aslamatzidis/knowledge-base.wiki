SET GLOBAL log_output = 'TABLE'; <br>
SET GLOBAL general_log = 'ON';

select event_time,user_host,thread_id,server_id,command_type,convert(argument USING utf8) <br>
from mysql.general_log where convert(argument USING utf8) not like '%DBeaver%' <br>
order by event_time desc;
 
SET GLOBAL general_log = 'OFF'; <br>
truncate mysql.general_log;
