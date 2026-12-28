# ClickHouse

ClickHouse is an open-source, column-oriented database designed for high-performance analytics and large-scale data processing.

In VC Hub, ClickHouse is used to store and query historical data, including Tag values and alarm records. It enables efficient data aggregation, statistical analysis, and report generation, especially for large datasets and long time ranges.

On this page, we will demonstrate how to connect VC Hub to ClickHouse.

1. On the "**Databases**" -> "**Database Connection**" page, click the "Add" button. 
   ![alt text](1.png)
2. In the following window, select ClickHouse and click the Next button. 
   ![alt text](23.png)
3. Get the information about the ClickHouse server, such as host, port, use SSL, user name, password, etc. Fill in the information into the configuration box and save it. (Note: The following data is only an example, please fill in according to the actual situation). 
   ![alt text](24.png)

    - Name: ClickHouse
    - Connection Protocol: HTTP
    - Host: localhost
    - Port: 8123
    - Use SSL: Enabled
          - Data is transmitted over an encrypted channel between the VC Hub and the clickhouse server, ensuring confidentiality and integrity. This prevents third parties from eavesdropping or tampering with the data, which is crucial when handling sensitive information.
    - Database Name: history
    - UserName: admin
    - Password: admin@12345 
    - Connection Timeout (ms): 10000

4. Click the **"OK"** button, the pop-up window closes and the database connection list is displayed. 
   ![alt text](25.png)