# Supported stats / PG version

## Legend:
symbol | meaning
--- | ---
Y | implemented and covered with integration tests
U | implemented and __not fully covered with integration tests__
N | not supported

## Overview
view / version | 11 | 10 | 9.6 | 9.5 | 9.4
--- |:---:|:---:|:---:|:---:|:---:
pg_stat_activity | Y | Y | Y | Y | - 
pg_stat_replication | U | U | U | Y | - 
pg_stat_wal_receiver | U | U | U | N | N 
pg_stat_subscription | U | U | N | N | N 
pg_stat_ssl | Y | Y | Y | Y | - 
pg_stat_progress_vacuum | U | U | U | N | N 
pg_stat_archiver | Y | Y | Y | Y | - 
pg_stat_bgwriter | Y | Y | Y | Y | - 
pg_stat_database | Y | Y | Y | Y | - 
pg_stat_database_conflicts | Y | Y | Y | Y | - 
pg_stat_all_tables | Y | Y | Y | Y | -  
pg_stat_sys_tables | Y | Y | Y | Y | -  
pg_stat_user_tables | Y | Y | Y | Y | -  
pg_stat_xact_all_tables | Y | Y | Y | Y | -  
pg_stat_xact_sys_tables | Y | Y | Y | Y | - 
pg_stat_xact_user_tables  | Y | Y | Y | Y | -  
pg_stat_all_indexes | Y | Y | Y | Y | - 
pg_stat_sys_indexes | Y | Y | Y | Y | - 
pg_stat_user_indexes | Y | Y | Y | Y | -  
pg_statio_all_tables | Y | Y | Y | Y | -  
pg_statio_sys_tables | Y | Y | Y | Y | - 
pg_statio_user_tables | Y | Y | Y | Y | -  
pg_statio_all_indexes | Y | Y | Y | Y | - 
pg_statio_sys_indexes | Y | Y | Y | Y | -  
pg_statio_user_indexes | Y | Y | Y | Y | - 
pg_statio_all_sequences | Y | Y | Y | Y | -  
pg_statio_sys_sequences | Y | Y | Y | Y | -  
pg_statio_user_sequences | Y | Y | Y | Y | -  
pg_stat_user_functions | Y | Y | Y | Y | -  
pg_stat_xact_user_functions | U | U | U | U | - 
pg_stat_statements | Y | Y | Y | Y | -  