# DE Zoomcamp HW Submission

This repository consists of my submissions from [Data Engineering Zoomcamp](https://github.com/DataTalksClub/data-engineering-zoomcamp) 2026.

# Modules

- [Module 1: Docker & SQL](#module-1-docker--sql)

## Module 1: Docker & SQL

### SQL

#### Q1. Understanding Docker images

Run docker with the python:3.13 image. Use an entrypoint bash to interact with the container. What's the version of pip in the image?

**Options:**

- [x] 25.3
- [ ] 24.3.1
- [ ] 24.2.1
- [ ] 23.3.1

**Solution:**

1. Create a [Dockerfile](/01-docker-sql/Dockerfile) for `python:3.13` image with entrypoint as `bash`

2. Build the docker image:

```bash
   cd 01-docker-sql-hw
   docker build -t py:v3.13 .
```

1. Run the image in interactive mode:

```bash
   docker run -it py:v3.13
```

1. Check the version of pip using:

```bash
   pip -V
```

**Answer:** `25.3`

![Answer for Q1](/assets/ans-q1.png)

---

#### Q2. Understanding Docker networking and docker-compose

Given the following docker-compose.yaml, what is the hostname and port that pgadmin should use to connect to the postgres database?

```yaml
services:
  db:
    container_name: postgres
    image: postgres:17-alpine
    environment:
      POSTGRES_USER: 'postgres'
      POSTGRES_PASSWORD: 'postgres'
      POSTGRES_DB: 'ny_taxi'
    ports:
      - '5433:5432'
    volumes:
      - vol-pgdata:/var/lib/postgresql/data

  pgadmin:
    container_name: pgadmin
    image: dpage/pgadmin4:latest
    environment:
      PGADMIN_DEFAULT_EMAIL: "pgadmin@pgadmin.com"
      PGADMIN_DEFAULT_PASSWORD: "pgadmin"
    ports:
      - "8080:80"
    volumes:
      - vol-pgadmin_data:/var/lib/pgadmin

volumes:
  vol-pgdata:
    name: vol-pgdata
  vol-pgadmin_data:
    name: vol-pgadmin_data
```

**Options:**

- [ ] postgres:5433
- [ ] localhost:5432
- [ ] db:5433
- [ ] postgres:5432
- [x] db:5432
If multiple answers are correct, select any

**Answer:** `db:5432`

Both images are running in the same Docker network, so for the `pgadmin` container, the `postgres` container named `db` is accessible within the local network environment. pgAdmin can connect using the service name `db` as the host with the default port `5432`.

In contrast, to connect to the PostgreSQL database from the host machine, we must use `localhost` as the host and `5433` (the exposed/mapped port) as the port.

---

### Prepare the Data

Download the green taxi trips data for November 2025:

```bash
wget https://d37ci6vzurychx.cloudfront.net/trip-data/green_tripdata_2025-11.parquet
```

```bash
wget https://github.com/DataTalksClub/nyc-tlc-data/releases/download/misc/taxi_zone_lookup.csv
```

---

#### Q3. Counting short trips

For the trips in November 2025 (lpep_pickup_datetime between '2025-11-01' and '2025-12-01', exclusive of the upper bound), how many trips had a `trip_distance` of less than or equal to 1 mile?

**Options:**

- [ ] 7,853
- [x] 8,007
- [ ] 8,254
- [ ] 8,421

**Answer:** `8,007`

```sql
SELECT COUNT(*) AS trip_count
FROM green_tripdata
WHERE 
    lpep_pickup_datetime >= '2025-11-01' AND 
    lpep_pickup_datetime < '2025-12-01' AND 
    trip_distance <= 1;
```

For pandas solution, check [jupyter notebook](/01-docker-sql/solution.ipynb).

---

#### Q4. Longest trip for each day

Which was the pick up day with the longest trip distance? Only consider trips with `trip_distance` less than 100 miles (to exclude data errors).

Use the pick up time for your calculations.

**Options:**

- [x] 2025-11-14
- [ ] 2025-11-20
- [ ] 2025-11-23
- [ ] 2025-11-25

**Answer:** `2025-11-14`

```sql
SELECT DATE(lpep_pickup_datetime) AS day
FROM green_tripdata
WHERE 
  trip_distance < 100
ORDER BY trip_distance DESC
LIMIT 1;
```

For pandas solution, check [jupyter notebook](/01-docker-sql/solution.ipynb).

---

#### Q5. Biggest pickup zone

Which was the pickup zone with the largest total_amount (sum of all trips) on November 18th, 2025?

**Options:**

- [x] East Harlem North
- [ ] East Harlem South
- [ ] Morningside Heights
- [ ] Forest Hills

**Answer:** `East Harlem North`

```sql
SELECT t.Zone, SUM(g.total_amount) AS max_total_amount
FROM green_tripdata g
JOIN taxi_zone t ON g.PULocationID = t.LocationID
WHERE 
    g.lpep_pickup_datetime >= '2025-11-18' AND 
    g.lpep_pickup_datetime < '2025-12-19'
GROUP BY t.Zone
ORDER BY max_total_amount DESC
LIMIT 1;
```

---

#### Q6. Largest tip

For the passengers picked up in the zone named "East Harlem North" in November 2025, which was the drop off zone that had the largest tip?

Note: it's tip , not trip. We need the name of the zone, not the ID.

**Options:**

- [ ] JFK Airport
- [x] Yorkville West
- [ ] East Harlem North
- [ ] LaGuardia Airport

**Answer:** `Yorkville West`

```sql
SELECT 
    t_dropoff.Zone AS dropoff_zone, 
    MAX(g.tip_amount) AS largest_tip
FROM green_tripdata g
JOIN taxi_zone t_pickup ON g.PULocationID = t_pickup.LocationID
JOIN taxi_zone t_dropoff ON g.DOLocationID = t_dropoff.LocationID
WHERE 
    t_pickup.Zone = 'East Harlem North' AND
    g.lpep_pickup_datetime >= '2025-11-01' AND 
    g.lpep_pickup_datetime < '2025-12-01'
GROUP BY t_dropoff.Zone
ORDER BY largest_tip DESC
LIMIT 1;
```

---

### Terraform

In this section homework we'll prepare the environment by creating resources in ~~GCP~~ AWS with Terraform. In your VM on AWS/Laptop/GitHub Codespace install Terraform. Copy the files from the course repo here to your VM/Laptop/GitHub Codespace.

Modify the files as necessary to create a ~~GCP Bucket~~ AWS S3 and ~~Big Query~~ AWS Redshift Dataset.

---

#### Q7. Terraform Workflow

Which of the following sequences, respectively, describes the workflow for:

- Downloading the provider plugins and setting up backend,
- Generating proposed changes and auto-executing the plan
- Remove all resources managed by terraform`

**Options**:

- [ ] terraform import, terraform apply -y, terraform destroy
- [ ] teraform init, terraform plan -auto-apply, terraform rm
- [ ] terraform init, terraform run -auto-approve, terraform destroy
- [x] terraform init, terraform apply -auto-approve, terraform destroy
- [ ] terraform import, terraform apply -y, terraform rm

**Answer**: `terraform init, terraform apply -auto-approve, terraform destroy`

The flow would be:

1. Initialize Terraform (`terraform init`)
2. After the [main.tf](/01-docker-sql/terraform/main.tf) is created and the configuration is added, apply with auto-approval (`terraform apply -auto-approve`)
3. Then remove the services (`terraform destroy`)

---
