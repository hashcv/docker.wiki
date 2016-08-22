<pre>
### size

SELECT nspname || '.' || relname AS "relation",
    pg_size_pretty(pg_relation_size(C.oid)) AS "size"
  FROM pg_class C
  LEFT JOIN pg_namespace N ON (N.oid = C.relnamespace)
  WHERE nspname NOT IN ('pg_catalog', 'information_schema')
  ORDER BY pg_relation_size(C.oid) DESC
  LIMIT 10;

### rows
select relname, reltuples from pg_class c
left join pg_namespace n on (n.oid = c.relnamespace)
where nspname not in ('pg_catalog', 'information_schema') and
  nspname !~ '^pg_toast' and relkind IN ('r') ORDER BY reltuples DESC;

select schemaname, relname, n_live_tup from pg_stat_user_tables  ;