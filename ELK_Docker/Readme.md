# ELK Monitoring Lab – Custom Dashboard

This lab demonstrates how to deploy and use the **ELK Stack (Elasticsearch, Logstash, Kibana)** with Docker.  
Metricbeat is used to collect real-time system and Docker metrics, which are then visualized in Kibana.

This submission includes **my own custom visualizations and dashboard**, making it different from the original template repository as required.

---

## My Custom Modifications

To ensure the lab is **not identical** to the provided repo, I created a **custom Kibana dashboard** using Metricbeat data.

My dashboard includes the following visualizations:

- **Docker CPU Usage Over Time**  
  *Line chart showing docker.cpu.total.pct across timestamps.*

- **Docker Memory Usage (Bytes)**  
  *Area chart using docker.memory fields to show memory usage trends.*

- **System Load (1-Minute Average)**  
  *Line chart based on system.load.1 to display system load over time.*

These visualizations provide insights into container and system performance while the ELK stack is running.

A screenshot of the dashboard is included as `dashboard.png`.

---

## How to Run the Lab

### 1. Start the ELK stack using Docker:
```bash
docker compose up
```

### 2. Open Kibana in your browser:
```
http://localhost:5601
```

### 3. Navigate to:
**Analytics → Dashboard → My Custom Metricbeat Dashboard**

Your custom visualizations will be displayed.

---

## Repository Structure

```
ELK_Docker/
    docker-compose.yml
    logstash/
    filebeat.yml
    metricbeat.yml
README.md
dashboard.png   ← screenshot of my custom dashboard
```

---

## Dashboard Screenshot

See **dashboard.png** for the final dashboard view.

---

## Summary

This lab demonstrates:
- Running ELK stack with Docker  
- Indexing real-time Metricbeat data into Elasticsearch  
- Creating a **custom Kibana dashboard**  
- Modifying the lab with my own visualizations (meeting assignment requirements)

