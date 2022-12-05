```
psql -c "COPY (SELECT * FROM positions) TO stdout WITH (FORMAT CSV, HEADER TRUE, FORCE_QUOTE *)" decentraland | pigz > /tmp/pgexport/decentraland-positions-2022
-12-05.csv.gz
psql -c "COPY (SELECT * FROM profiles) TO stdout WITH (FORMAT CSV, HEADER TRUE, FORCE_QUOTE *)" decentraland | pigz > /tmp/pgexport/decentraland-profiles-2022-1
2-05.csv.gz
psql -c "COPY (SELECT * FROM events) TO stdout WITH (FORMAT CSV, HEADER TRUE, FORCE_QUOTE *)" decentraland | pigz > /tmp/pgexport/decentraland-events-2022-12-05.
csv.gz
psql -c "COPY (SELECT * FROM servers) TO stdout WITH (FORMAT CSV, HEADER TRUE, FORCE_QUOTE *)" decentraland | pigz > /tmp/pgexport/decentraland-servers-2022-12-05.csv.gz
```