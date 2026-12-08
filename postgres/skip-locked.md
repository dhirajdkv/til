# FOR UPDATE SKIP LOCKED

`SELECT ... FOR UPDATE SKIP LOCKED LIMIT 10` lets several workers pull jobs from one table without grabbing the same rows.
