# Java Spring Boot Coding Exercise

## Exercise Overview
SecureFlight is a new airline aiming to break into the flight market. They have hired you to create an application to manage their passengers and flights. The company has implemented the following features in their app:

1. Retrieve all flights.
2. Retrieve a single flight using the flight ID.
3. Update details of an existing flight.

Preloaded data will be provided, so you can work with it initially.

## Priorities
The backlog has different priorities that you should focus on:

1. **Fix existing bugs**: The endpoints to retrieve a flight by ID and update a flight are not working.
2. **Add features**:
    - Link passengers to flights.
    - Remove a passenger from a flight.

## Additional Considerations
SecureFlight has some questions about implementation, specifically regarding:

- How to add Authentication and Authorization for different staff members of the airline.

You can extend the features as much as you want to showcase your abilities and create a helpful and complete system. Using Spring Boot is the only requirement—you are free to choose whatever libraries you deem necessary. PostgreSQL will be used as the database.

The existing code may contain bad practices. Communicate any issues you identify as bad practices (you don’t need to fix them).

Using Java 17+, employing a logger in meaningful situations, adding validations, and having proper error handling will give you extra points. Skipping one or all these bonus areas won’t result in your dismissal.

Communicate any assumptions and design decisions you have made.

Your evaluation will be based on:
- How you structure your code.
- The best practices you follow.
- Your code's readability and reusability.
- Design patterns and scalability.
- Tool choice and other factors.

## Running the Application
To run the Spring Boot application and access the H2 console, follow these steps:

1. Start the Spring Boot application.
2. Access the H2 console at [http://localhost:8080/h2-console](http://localhost:8080/h2-console).
3. Use the following JDBC URL: `jdbc:h2:mem:testdb`.
4. User Name: sa
5. Password: password

The database schema is created based on the file **src/main/resources/schema.sql**.