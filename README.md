# API Testing 

### Project Overview

This project focuses on functional API testing and basic performance testing of a public REST API using **Postman** and **Apache JMeter**.

The purpose of this assignment is to validate API endpoints, verify HTTP status codes and response data, automate test cases using Postman scripts, and evaluate API performance under simulated user load using JMeter.

### Tools & Technologies

- **Postman** – API testing and automated test scripts
- **Apache JMeter 5.6.3** – Performance and load testing
- **JSONPlaceholder** – Public REST API
- **Java JDK 21** – Required to run Apache JMeter
- **Git & GitHub** – Version control and project submission

### API Under Test

Base URL:

`https://jsonplaceholder.typicode.com`

JSONPlaceholder is a free fake REST API used for testing and prototyping.

### API Endpoints Tested

| HTTP Method | Endpoint | Description |
|---|---|---|
| GET | `/posts` | Retrieve all posts |
| GET | `/posts/1` | Retrieve a single post |
| POST | `/posts` | Create a new post |
| PUT | `/posts/1` | Update an existing post |
| DELETE | `/posts/1` | Delete a post |

### 1. Functional API Testing – Postman

Five API requests were created and executed in Postman.

Automated test scripts were added to validate the following:

- HTTP status codes
- Response time (below 2000ms)
- Response structure and data types
- Required fields
- Post ID and user ID
- Correct title and body values
- Successful API responses

**Test Results:**

| API Request | Test Cases | Result |
|---|---:|---|
| GET All Posts | 5 | Passed |
| GET Single Post | 5 | Passed |
| POST Create Post | 5 | Passed |
| PUT Update Post | 5 | Passed |
| DELETE Post | 5 | Passed |
| **Total** | **25** | **25 Passed** |

**Functional Testing Summary:** All 25 automated test cases passed successfully.

### 2. Performance Testing – Apache JMeter

Apache JMeter was used to perform basic load testing on the GET All Posts endpoint.

**Test Configuration:**

| Setting | Value |
|---|---:|
| Number of Threads (Users) | 10 |
| Ramp-Up Period | 5 seconds |
| Loop Count | 5 |
| Total Requests | 50 |
| HTTP Method | GET |
| Endpoint | `/posts` |

**Performance Test Results:**

| Metric | Result |
|---|---:|
| Total Samples | 50 |
| Average Response Time | 60 ms |
| Minimum Response Time | 10 ms |
| Maximum Response Time | 975 ms |
| Standard Deviation | 154.45 ms |
| Error Rate | 0.00% |
| Throughput | 10.9 requests/sec |
| Received KB/sec | 304.85 |
| Sent KB/sec | 1.47 |
| Average Bytes | 28,550.5 |

**Performance Testing Summary:**

- All 50 requests completed successfully.
- No request errors were recorded.
- Average response time was 60 milliseconds.
- Maximum response time was 975 milliseconds.
- Throughput was approximately 10.9 requests per second.

### Project Deliverables

The project includes:

- Postman API testing collection and automated test scripts
- Postman workspace configuration files
- Apache JMeter test plan (`API_Performance_Test.jmx`)
- JMeter performance testing screenshots

### Important Note

JSONPlaceholder is a simulated REST API. POST, PUT, and DELETE requests return simulated successful responses, but changes are not permanently saved to its server database.

### Conclusion

This assignment provided practical experience in REST API testing, HTTP methods, response validation, automated test scripting, and performance testing.

Postman was used to validate API functionality through 25 automated test cases, while Apache JMeter was used to evaluate API performance with 50 requests and 10 virtual users.

All functional test cases passed, and the JMeter test recorded a 0% error rate.

---

**Project:** API Testing – Assignment 4  
**Program:** 10Pearls Shine Internship  
**Testing Tools:** Postman & Apache JMeter
