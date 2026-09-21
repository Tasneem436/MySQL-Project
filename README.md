# MySQL-Project  Shipment and Delivery
To manage and track shipment and delivery details efficiently.Created database tables, inserted shipment data, and used SQL queries (SELECT, JOIN, WHERE) to analyze delivery status and shipment details..Built a structured database system that helps track shipments easily and reduces manual tracking effort.

                   -- Project--
-- Title : Shipment & Delivery Tracking System.

-- Create Table--
-- 1 TABLE

 CREATE TABLE Client_Details (
 client_id INT AUTO_INCREMENT PRIMARY KEY,
 client_name VARCHAR(100) NOT NULL, 
 city VARCHAR(50)
 );
 
 -- 2 TABLE--
 
 CREATE TABLE Delivery_Partners ( 
 partner_id INT AUTO_INCREMENT PRIMARY KEY, 
 partner_name VARCHAR(100) NOT NULL, 
 city VARCHAR(50)
 );
 
 -- 3 TABLE --
 
CREATE TABLE Shipments (
shipment_id INT AUTO_INCREMENT PRIMARY KEY,
client_id INT, partner_id INT, 
shipment_date DATE, 
weight_kg DECIMAL(6,2), 
status VARCHAR(50), 
delivery_time INT,
FOREIGN KEY (client_id) REFERENCES Client_Details(client_id), 
FOREIGN KEY (partner_id) REFERENCES Delivery_Partners(partner_id) );

-- 4 TABLE --

CREATE TABLE Tracking_Updates(
tracking_id INT AUTO_INCREMENT PRIMARY KEY,
shipment_id INT,
current_status VARCHAR(50),
update_date DATE,
FOREIGN KEY (shipment_id) REFERENCES Shipments(shipment_id) );

-- 5 TABLE --

CREATE TABLE Payments(
 payment_id INT AUTO_INCREMENT PRIMARY KEY,
 shipment_id INT,
 base_amount DECIMAL(8,2), 
 tax DECIMAL(8,2), 
 FOREIGN KEY (shipment_id) REFERENCES Shipments(shipment_id) );
 
 Show tables;
 drop table payments;
 
 -- DATA OF TABLE 1 --
 
 INSERT INTO Client_Details (client_name, city) VALUES
 ('Ayaan Khan', 'Mumbai'),
 ('Sara Ali', 'Pune'),
 ('Rahul Mehta', 'Delhi'), 
 ('Anita Sharma','Bangalore'),
 ('Zoya Shaikh', 'Hyderabad'), 
 ('Karan Patel', 'Ahmedabad'), 
 ('Neha Verma', 'Indore'),
 ('Imran Sheikh', 'Nagpur'),
 ('Pooja Nair', 'Kochi'),
 ('Rohit Malhotra', 'Chandigarh');
 
  -- DATA OF TABLE 2 --
 
 INSERT INTO Delivery_Partners (partner_name, city) VALUES
 ('FastExpress', 'Mumbai'),
 ('QuickShip', 'Delhi'), 
 ('SafeCourier', 'Bangalore'), 
 ('SpeedGo', 'Pune'),
 ('TrackOn', 'Hyderabad');
 
   -- DATA OF TABLE 3 --
 
 INSERT INTO Shipments (client_id, partner_id, shipment_date, weight_kg, status, delivery_time) VALUES
 (1, 1, '2024-01-05', 10.50, 'Delivered', 2), 
 (2, 2, '2024-01-07', 5.75, 'In Transit', 3),
 (3, 1, '2024-01-09', 12.00, 'Delivered', 1), 
 (4, 3, '2024-01-10', 7.25, 'Delivered', 2),
 (5, 4, '2024-01-12', 9.00, 'In Transit', 4), 
 (6, 5, '2024-01-14', 15.40, 'Delivered', 3), 
 (7, 2, '2024-01-15', 6.80, 'Delivered', 2), 
 (8, 3, '2024-01-17', 11.20, 'In Transit', 5),
 (9, 4, '2024-01-18', 4.60, 'Delivered', 1), 
 (10, 5, '2024-01-20', 13.90, 'Delivered', 2);
 
 
 Select * from shipments;

  -- DATA OF TABLE 4 --

 INSERT INTO Tracking_Updates (shipment_id, current_status, update_date) VALUES
 (1, 'Picked Up', '2024-01-05'), 
 (1, 'Delivered', '2024-01-07'), 
 (2, 'In Transit', '2024-01-08'), 
 (3, 'Delivered', '2024-01-11'),
 (4, 'Delivered', '2024-01-12'),
 (5, 'In Transit', '2024-01-13'),
 (6, 'Delivered', '2024-01-15'), 
 (7, 'Delivered', '2024-01-16'), 
 (8, 'In Transit', '2024-01-18'),
 (9, 'Delivered', '2024-01-19');
 
   -- DATA OF TABLE 5 --
 
 INSERT INTO Payments (shipment_id, base_amount, tax) VALUES 
 (1, 500, 50), 
 (2, 300, 30), 
 (3, 600, 60), 
 (4, 400, 40), 
 (5, 450, 45), 
 (6, 800, 80),
 (7, 350, 35), 
 (8, 550, 55), 
 (9, 280, 28), 
 (10, 700, 70);
 

 -- ARITHMETIC OPERATOR  (+, -, *, /)
 -- Calculate the total amount for each shipment by adding base amount and tax
 SELECT shipment_id, base_amount + tax AS total_amount FROM Payments;
 
 -- Calculate discount (10%) on base amount
 SELECT shipment_id, base_amount, base_amount * 0.10 AS discount 
 FROM Payments;
 
 -- LIKE OPERATOR (Wildcard Operator)
 -- Find clients whose names begin with ‘A’.
 SELECT * FROM Client_Details WHERE client_name LIKE 'A%';
 
 -- City containing 'del' 
 SELECT * FROM Client_Details WHERE city LIKE '%del%';
 
 
 -- ORDER BY ASC - (Default)
 -- Display all shipment records ordered by shipment date in ascending order.
 SELECT * FROM Shipments ORDER BY shipment_date ASC;
 
 -- ORDER BY DESC
 -- List shipments from the heaviest to the lightest
 SELECT * FROM Shipments ORDER BY weight_kg DESC;
 
 -- LIMIT
 -- Show the latest 5 shipment records.
 SELECT * FROM Shipments ORDER BY shipment_date DESC LIMIT 5;
 
 -- OFFSET
 -- Skip the first 3 clients and show the next 5.
 SELECT client_id, client_name, city
FROM Client_Details
LIMIT 5 OFFSET 3;
 
-- DISTINCT
-- List all cities where clients are located.
 SELECT DISTINCT city FROM Client_Details;
 
 
 -- GROUP BY WITH HAVING
 SELECT partner_id, COUNT(*) AS total_shipments
 FROM Shipments
 GROUP BY partner_id 
 HAVING COUNT(*) > 1;
 
--  Count shipments per client
SELECT client_id, COUNT(*) AS total_shipments 
FROM Shipments 
GROUP BY client_id;

-- JOINS--
 
 -- List all shipments with client and partner details using JOINs.
 SELECT s.shipment_id, c.client_name, d.partner_name, s.status
 FROM Shipments s 
 JOIN Client_Details c 
 ON s.client_id = c.client_id 
 JOIN Delivery_Partners d 
 ON s.partner_id = d.partner_id;
 
 -- Shipment with partner and payment info
 SELECT s.shipment_id, d.partner_name, p.base_amount, p.tax
 FROM Shipments s
 JOIN Delivery_Partners d
 ON s.partner_id = d.partner_id
 JOIN Payments p
 ON s.shipment_id = p.shipment_id;
 
 -- SUBQUERY
 
 -- Find all shipments associated with the delivery partner FastExpress.
 SELECT * FROM Shipments
 WHERE partner_id = ( SELECT partner_id FROM Delivery_Partners WHERE partner_name = 'FastExpress' );
 
 -- Clients who have shipments
 SELECT * FROM Client_Details
 WHERE client_id IN
 (SELECT DISTINCT client_id FROM Shipments);
 
-- RANK & DENSE_RANK

-- Rank delivery partners based on total shipments, and if counts are same, order by partner_id.
SELECT partner_id,
    COUNT(*) AS total_shipments,
    RANK() OVER (ORDER BY COUNT(*) DESC, partner_id ASC) AS rank_no,
    DENSE_RANK() OVER (ORDER BY COUNT(*) DESC) AS dense_rank_no
FROM Shipments
GROUP BY partner_id;


 
 -- Create a view to show shipment, client, and delivery partner details.”
 
 CREATE VIEW shipment_report AS
SELECT s.shipment_id,
       c.client_name,
       d.partner_name,
       s.weight_kg
FROM Shipments s
JOIN Client_Details c ON s.client_id = c.client_id
JOIN Delivery_Partners d ON s.partner_id = d.partner_id;
