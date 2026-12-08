# Partial indexes

`CREATE INDEX ... WHERE status = 'pending'` indexes only the rows you query, so it stays small.
