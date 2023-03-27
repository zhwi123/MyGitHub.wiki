select object_name,machine,s.sid,s.serial#
    from v$locked_object l,dba_objects o ,v$session s
    where l.object_id　=　o.object_id and l.session_id=s.sid;
然后我们就可以得到锁表的session id 和 serialid
使用如下命令可以杀掉session：

alter system kill session '222,333'; (其中222,333分别是上面查询出的sid,serial#)
这样是可以解决死锁的问题的，但是见效比较慢，因为这种做法，其实不会马上杀掉session，是把session标记为"kill"状态，一定时间后再清楚（2小时？）
还有一种见效特别快的操作：
　　查询session 的process id：
select s.sid,p.spid, osuser, s.program
     from v$session s,v$process p
     where s.paddr=p.addr and s.sid = 222
spid 即为session的系统线程。
在unix、linux上，使用root用户，kill线程：　　
kill -9 5555  # 5555即为上面查询出的spid
在windos 上使用：　　
orakill orcl
5555  # 5555即为上面查询出的spid