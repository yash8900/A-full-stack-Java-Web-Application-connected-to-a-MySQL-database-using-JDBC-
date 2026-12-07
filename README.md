# Java JDBC & MySQL Web Application

A full-stack Java Web Application connected to a MySQL database using **JDBC**. Built and tested in **VS Code**, it uses `PreparedStatement` and `try-with-resources` for safe database operations, and includes a `setup.sql` script for instant schema setup.

**Tech Stack:** Java, JDBC, MySQL, HTML, CSS, JavaScript

## Quick JDBC Connection Example (`SimpleJdbc.java`)

```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.ResultSet;
import java.sql.Statement;

public class SimpleJdbc {
    public static void main(String[] args) {
        String url = "jdbc:mysql://localhost:3306/school";
        String user = "root";
        String password = "Yours Password";

        try (Connection conn = DriverManager.getConnection(url, user, password);
             Statement stmt = conn.createStatement();
             ResultSet rs = stmt.executeQuery("SELECT * FROM students")) {

            while (rs.next()) {
                System.out.println(
                    rs.getInt("id") + " - " +
                    rs.getString("name") + " : " +
                    rs.getInt("marks")
                );
            }

        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
