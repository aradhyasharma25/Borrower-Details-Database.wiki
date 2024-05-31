Welcome to the Borrower-Details-Database wiki!

### Problem Statement
In the previous system, each customer's information was maintained in a separate Excel sheet. Each Excel file contained multiple worksheets capturing various details about the customer. These included demographic information, bank statement history, and other personal data such as the number of family members and the number of vehicles owned. This method of storing data presented several challenges, including difficulties in data retrieval, lack of standardization, and increased risk of data inconsistency.

To improve efficiency and ensure data integrity, it became necessary to consolidate all this information into a single, centralized database. MySQL was chosen as the preferred platform for this database due to its robustness, scalability, and compatibility with our existing systems. The goal was to create a streamlined process that could update the database with new customer information seamlessly.

### Approach
The approach to solve this problem involved the following steps:

1. **Data Importation**:
   - Utilized Jupyter Notebook as the primary tool for data manipulation and transformation. 
   - Imported the Excel file for each customer, ensuring that the data from all relevant worksheets was captured.
   - Used the Pandas library to read the Excel files and convert the data into structured data frames. Each worksheet within an Excel file was converted into a corresponding data frame, providing a clear and organized structure for the data.

2. **Data Structuring**:
   - Cleaned and formatted the data frames to ensure consistency and accuracy. This included handling missing values, normalizing data formats, and validating the data against predefined criteria.
   - Mapped the data frames to the corresponding tables in the MySQL database. This involved creating schemas that accurately reflected the structure of the data.

3. **Database Connection**:
   - Established a connection between Jupyter Notebook and the MySQL database using appropriate connectors.
   - Wrote SQL queries to insert the data from the data frames into the database tables. Ensured that each insertion was handled in a way that updated the database without causing duplication or data conflicts.

4. **Automation**:
   - Developed a reusable script that could process additional customer Excel files and update the database accordingly. 
   - Ensured that each execution of the script would check for existing records and update them if necessary, or insert new records if they did not already exist.

5. **Testing and Validation**:
   - Thoroughly tested the entire process with a variety of customer files to ensure reliability and accuracy.
   - Validated the data in the MySQL database to confirm that all information was correctly imported and structured.

By following this approach, we successfully transitioned from a disjointed and manual Excel-based system to a centralized and automated database solution. This not only enhanced data accessibility and management but also laid a foundation for future scalability and integration with other systems.