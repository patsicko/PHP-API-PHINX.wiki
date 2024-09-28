## A comprehensive list of common database queries you can perform using prepared statements in PHP:
## 1. Connect to Database
```
$conn = new mysqli($servername, $username, $password, $database);
```
### 2. Insert Data

```
$stmt = $conn->prepare("INSERT INTO users (name, email) VALUES (?, ?)");
$stmt->bind_param("ss", $name, $email);
$stmt->execute();
$stmt->close();
```
## 3. Select Data
### Select All Records:

```
$stmt = $conn->prepare("SELECT * FROM users");
$stmt->execute();
$result = $stmt->get_result();
while ($row = $result->fetch_assoc()) {
    echo $row['name'];
}
$stmt->close();
```
### Select with a WHERE Clause:

```
$stmt = $conn->prepare("SELECT * FROM users WHERE email = ?");
$stmt->bind_param("s", $email);
$stmt->execute();
$result = $stmt->get_result();
while ($row = $result->fetch_assoc()) {
    echo $row['name'];
}
$stmt->close();
```
## 4. Update Data

```
$stmt = $conn->prepare("UPDATE users SET name = ? WHERE email = ?");
$stmt->bind_param("ss", $name, $email);
$stmt->execute();
$stmt->close();
```
## 5. Delete Data

```
$stmt = $conn->prepare("DELETE FROM users WHERE email = ?");
$stmt->bind_param("s", $email);
$stmt->execute();
$stmt->close();
```
## 6. Count Records

```
$stmt = $conn->prepare("SELECT COUNT(*) as total FROM users");
$stmt->execute();
$result = $stmt->get_result();
$row = $result->fetch_assoc();
echo $row['total'];
$stmt->close();
```
## 7. Check for Existence

```
$stmt = $conn->prepare("SELECT EXISTS(SELECT 1 FROM users WHERE email = ?)");
$stmt->bind_param("s", $email);
$stmt->execute();
$result = $stmt->get_result();
$row = $result->fetch_row();
if ($row[0]) {
    echo "User exists";
}
$stmt->close();
```
## 8. Prepared Statements with Multiple Parameters
### Inserting Multiple Rows:

```
$stmt = $conn->prepare("INSERT INTO users (name, email) VALUES (?, ?)");
foreach ($users as $user) {
    $stmt->bind_param("ss", $user['name'], $user['email']);
    $stmt->execute();
}
$stmt->close();
```
## 9. Using Transactions
```
$conn->begin_transaction();
try {
    $stmt1 = $conn->prepare("INSERT INTO users (name, email) VALUES (?, ?)");
    $stmt1->bind_param("ss", $name1, $email1);
    $stmt1->execute();
    
    $stmt2 = $conn->prepare("INSERT INTO users (name, email) VALUES (?, ?)");
    $stmt2->bind_param("ss", $name2, $email2);
    $stmt2->execute();
    
    $conn->commit(); // Commit the transaction
} catch (Exception $e) {
    $conn->rollback(); // Rollback the transaction on error
}
$stmt1->close();
$stmt2->close();
```
## 10. Prepared Statements with JOIN Queries

```
$stmt = $conn->prepare("SELECT users.name, orders.amount FROM users JOIN orders ON users.id = orders.user_id WHERE users.email = ?");
$stmt->bind_param("s", $email);
$stmt->execute();
$result = $stmt->get_result();
while ($row = $result->fetch_assoc()) {
    echo $row['name'] . ": " . $row['amount'];
}
$stmt->close();
```
## 11. Using LIKE for Pattern Matching
```
$stmt = $conn->prepare("SELECT * FROM users WHERE name LIKE ?");
$search = "%John%"; // Search for names containing "John"
$stmt->bind_param("s", $search);
$stmt->execute();
$result = $stmt->get_result();
while ($row = $result->fetch_assoc()) {
    echo $row['name'];
}
$stmt->close();
```
## 12. Handling Errors
```
$stmt = $conn->prepare("SELECT * FROM users WHERE email = ?");
if (!$stmt) {
    die("Prepare failed: " . $conn->error);
}
$stmt->bind_param("s", $email);
$stmt->execute();
$result = $stmt->get_result();
$stmt->close();
```
### Summary of Query Types
- Insert: Adding new records.
- Select: Retrieving data with and without conditions.
- Update: Modifying existing records.
- Delete: Removing records.
- Count: Counting records.
- Existence Check: Checking if a record exists.
- Transactions: Grouping multiple operations.
- Join Queries: Combining rows from two or more tables.
- Pattern Matching: Searching for records based on a pattern.
### Best Practices
- Always use prepared statements to prevent SQL injection.
- Validate and sanitize user inputs before binding them to your SQL statements.
- Close prepared statements with $stmt->close() to free resources.
- Use transactions when executing multiple related queries to ensure data integrity.
Prepared statements provide a robust and secure way to interact with a MySQL database in PHP, making it easier to handle dynamic queries while preventing vulnerabilities.




