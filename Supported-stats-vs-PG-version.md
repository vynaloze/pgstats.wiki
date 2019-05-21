# Supported stats / PG version

## Legend:
symbol | meaning
--- | ---
Y | implemented and covered with integration tests
U | implemented and __not fully covered with integration tests__
N | not implemented

## Overview
view / version | 11 | 10 | 9.6 | 9.5 | 9.4
--- |:---:|:---:|:---:|:---:|:---:
pg_stat_activity | N | Y | N | N | N 
pg_stat_replication | N | U | N | N | N 
pg_stat_wal_receiver | N | U | N | N | N 
pg_stat_subscription | N | U | N | N | N 
pg_stat_ssl | N | Y | N | N | N 
pg_stat_progress_vacuum | N | U | N | N | N 
pg_stat_archiver | N | Y | N | N | N 
pg_stat_bgwriter | N | Y | N | N | N 
pg_stat_database | N | Y | N | N | N 
pg_stat_database_conflicts | N | Y | N | N | N 
pg_stat_all_tables | N | Y | N | N | N 
pg_stat_sys_tables | N | Y | N | N | N 
pg_stat_user_tables | N | Y | N | N | N 
pg_stat_xact_all_tables | N | Y | N | N | N 
pg_stat_xact_sys_tables | N | Y | N | N | N 
pg_stat_xact_user_tables  | N | Y | N | N | N 
pg_stat_all_indexes | N | Y | N | N | N 
pg_stat_sys_indexes | N | Y | N | N | N 
pg_stat_user_indexes | N | Y | N | N | N 
pg_statio_all_tables | N | Y | N | N | N 
pg_statio_sys_tables | N | Y | N | N | N 
pg_statio_user_tables | N | Y | N | N | N 
pg_statio_all_indexes | N | Y | N | N | N 
pg_statio_sys_indexes | N | Y | N | N | N 
pg_statio_user_indexes | N | Y | N | N | N 
pg_statio_all_sequences | N | Y | N | N | N 
pg_statio_sys_sequences | N | Y | N | N | N 
pg_statio_user_sequences | N | Y | N | N | N 
pg_stat_user_functions | N | Y | N | N | N 
pg_stat_xact_user_functions | N | U | N | N | N 
pg_stat_statements | N | Y | N | N | N 