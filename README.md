# A-full-stack-Java-Web-Application-connected-to-a-MySQL-database-using-JDBC-
A full-stack Java Web Application connected to a MySQL database using JDBC. Built and tested in VS Code, it uses PreparedStatement and try-with-resources for safe database operations, and includes a setup.sql script for instant schema setup. Tech Stack: Java, JDBC, MySQL.

import java.sql.*;
public class SimpleJdbc {
 public static void main(String[] args) {
 String url = "jdbc:mysql://localhost:3306/
school";
 String user = "root";
 String password = "*******";
 try (Connection conn =
DriverManager.getConnection(url, user, password);
 Statement stmt = conn.createStatement();
 ResultSet rs = stmt.executeQuery("SELECT *
FROM students")) {
 while (rs.next()) {
 System.out.println(rs.getInt("id") + " - "
+
 rs.getString("name") + " : " +
rs.getInt("marks"));
 }
 } catch (Exception e) { e.printStackTrace(); }
 }
