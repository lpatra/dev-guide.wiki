### Login with mongo cli
```bash
mongo -h localhost -u root
```

### Create a table with indexes for geospatial queries
```bash
use test
db.places.drop()
db.places.createIndex({mapLocation: "2dsphere"})
db.places.save({name: 'MyTestPlace', mapLocation: {type: "Point", coordinates: [72.856077, 12.848447]}})

```

### Query geospatial indexed table for a radius query
```bash
``` 