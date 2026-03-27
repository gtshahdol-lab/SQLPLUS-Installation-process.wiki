#STEP 1
CAT /etc/oratab - 
1️⃣ cat क्या है?
cat का मतलब concatenate होता है।
इसका उपयोग किसी file का content (अंदर का text) स्क्रीन पर दिखाने के लिए किया जाता है।
2️⃣ /etc/oratab क्या है?
/etc/oratab एक configuration file होती है जिसमें Oracle databases और उनके Oracle Home path की जानकारी रहती है।
3️⃣ cat /etc/oratab क्या करता है?
यह command /etc/oratab file को पढ़कर उसका पूरा content terminal पर दिखा देता है।
<img width="1028" height="511" alt="image" src="https://github.com/user-attachments/assets/5954da5b-bbab-4d9d-add7-126ec6e8a841" />
after press inter you will get this screen

<img width="1046" height="558" alt="image" src="https://github.com/user-attachments/assets/611c3422-6401-4a32-80a7-cfa0adc733a7" />
this screen are apper for two data base file 1. prod: and 2. prods: 

##Step 2
ps -ef | grep pmon - 
1️⃣ ps -ef क्या है?
ps = process status
-e = system के सभी processes दिखाना
-f = full format में जानकारी दिखाना (PID, user, time आदि)
👉 मतलब: ps -ef चलाने पर system में चल रहे सभी processes की list दिखती है।
2️⃣ grep pmon क्या है?
grep का उपयोग search/filter करने के लिए होता है।
यहाँ pmon keyword search किया जा रहा है।
👉 मतलब: सिर्फ वही process दिखेंगे जिनमें pmon लिखा होगा।
3️⃣ PMON क्या है?
PMON = Process Monitor
यह Oracle का background process होता है जो:
failed user processes को cleanup करता है
resources free करता है
database instance को manage करने में मदद करता है
<img width="1030" height="503" alt="image" src="https://github.com/user-attachments/assets/f1eb7d43-a860-4a5c-8ba0-c3d18b3cfdbf" />
STEP 3 
. oraenv -
1️⃣ . oraenv क्या है?
यह command Oracle database का environment set करने के लिए इस्तेमाल होती है।
जब server में multiple Oracle databases होते हैं, तब यह command सही ORACLE_HOME और ORACLE_SID सेट करती है।
<img width="1005" height="525" alt="image" src="https://github.com/user-attachments/assets/019a372c-3bfc-45cc-87d4-ca88fddccc93" />
? prod
1️⃣ PROD क्या है?
PROD = Production
यह वह environment होता है जहाँ real users और real data के साथ system चलता है।
<img width="1037" height="291" alt="image" src="https://github.com/user-attachments/assets/9355cadc-1d3e-4f88-8338-51529b8dfa0c" />
STEP 4  FOR LOGIN SQLPLUS USER 
# sqlplus hr --------------
1️⃣ sqlplus क्या है?
SQL*Plus Oracle का command line tool है जिससे:
Database से connect करते हैं
SQL queries चलाते हैं
Database manage करते हैं
2️⃣ hr क्या है?
hr Oracle का एक sample user/schema होता है।
HR schema में example tables होती हैं जैसे:
employees
departments
jobs
<img width="941" height="198" alt="image" src="https://github.com/user-attachments/assets/81662ed6-e629-4712-9043-466406d72c2d" />
after inter password -oracle and you will get sql> terminal 
<img width="938" height="197" alt="image" src="https://github.com/user-attachments/assets/255a7223-d5d0-429a-aad7-c9ce0284cad6" />
STEP 5
# select * from tab;
select * from tab; एक Oracle SQL query है जिसका उपयोग current user/schema की सभी tables देखने के लिए किया जाता है।
1️⃣ select क्या है?
SELECT का उपयोग database से data निकालने (retrieve करने) के लिए होता है।
2️⃣ * का मतलब
* का मतलब सभी columns।
3️⃣ tab क्या है?
TAB Oracle में एक system view है जो current user की tables की list दिखाती है।
<img width="934" height="112" alt="image" src="https://github.com/user-attachments/assets/0c447242-7186-4139-b95d-b84eb417b8ed" />
<img width="1061" height="548" alt="image" src="https://github.com/user-attachments/assets/e1194854-1f58-42d5-bec6-a043f75ecb26" />
# col tname for a20

col tname for a20 SQL*Plus formatting command है, जिसका उपयोग output को format करने के लिए किया जाता है।
1️⃣ col क्या है?
col = COLUMN
यह command SQL*Plus में column की display width सेट करने के लिए उपयोग होती है।
2️⃣ tname क्या है?
tname table name column है जो आमतौर पर इस query में आता है:
<img width="663" height="423" alt="image" src="https://github.com/user-attachments/assets/d3c0cc81-26d6-4aac-8e55-af47d68c4e63" />

# desc employees

desc employees Oracle SQL*Plus command है, जिसका उपयोग employees table की structure (columns की जानकारी) देखने के लिए किया जाता है।
1️⃣ desc क्या है?
desc = describe
यह command किसी table या object की structure दिखाती है।
<img width="875" height="379" alt="image" src="https://github.com/user-attachments/assets/db2997a5-9cbc-45a1-8e32-fb7b2602adf4" />
# Retrieve the first and last names of all employees.
SCRIPT IS ---
select first_name,last_name from employees;

# इसका मतलब
SELECT → database से data निकालने के लिए
first_name, last_name → ये दो columns select किए जा रहे हैं
FROM employees → data employees table से लिया जाएगा
Query क्या करेगी
यह query employees table से सभी employees का first name और last name दिखाएगी।

<img width="640" height="488" alt="image" src="https://github.com/user-attachments/assets/43ba8fd9-a2df-41f2-8ec9-0f39de3469ed" />

# Show all employees whose salary greater then 4000 or less then 14000

Explanation

SELECT * → सभी columns दिखाएगा

FROM employees → employees table से data लेगा

WHERE → condition लगाने के लिए

salary > 4000 OR salary < 14000 →

salary 4000 से ज्यादा या

salary 14000 से कम

Select * from employees where salary < 4000 or salary > 140000;

<img width="1080" height="404" alt="image" src="https://github.com/user-attachments/assets/d859e91d-f337-4efd-aa31-f94427c29ec7" />


select * from employees where salary > 5000;
Explanation

SELECT * → सभी columns दिखाएगा

FROM employees → employees table से data लेगा

WHERE salary > 5000 → सिर्फ वही employees दिखेंगे जिनकी salary 5000 से ज्यादा है

<img width="1297" height="503" alt="image" src="https://github.com/user-attachments/assets/f5cd0f86-c75d-4751-907e-9316de5f66a0" />

# SELECT * FROM employees WHERE department_id = 90;
Explanation

SELECT * → सभी columns दिखाएगा

FROM employees → employees table से data लेगा

WHERE department_id = 90 → सिर्फ वही employees जिनका department 90 है
<img width="1311" height="309" alt="image" src="https://github.com/user-attachments/assets/ac1114e2-f6c3-4973-950b-3776699c23b7" />

# SELECT * FROM employees WHERE job_id = 'man';

<img width="697" height="125" alt="image" src="https://github.com/user-attachments/assets/f93b2084-1142-4c2c-88b5-a6bee096a224" />
 
STEP 

# List employees without department

# SELECT employee_id, first_name, last_name FROM employees WHERE department_id IS NULL;

SELECT → कौन-कौन से columns दिखाने हैं
FROM employees → employees table से data लेना है
WHERE department_id IS NULL → केवल वे employees जिनका department नहीं है
👉 IS NULL इसलिए use करते हैं क्योंकि SQL में NULL को = से compare नहीं किया जाता।

<img width="1017" height="174" alt="image" src="https://github.com/user-attachments/assets/2951dc76-d051-42db-ba02-6846f23e9a74" />

#  9. Question: Show employees with a commission percentage.

SELECT employee_id, first_name, last_name, commission_pct FROM employees WHERE commission_pct IS NOT NULL;

SELECT employee_id, first_name, last_name, commission_pct
→ ये columns result में दिखेंगे।
FROM employees
→ data employees table से लिया जाएगा।
WHERE commission_pct IS NOT NULL
→ केवल वही employees दिखेंगे जिनको commission मिलता है।
⚠️ SQL में NULL को compare करने के लिए IS NOT NULL use करते हैं, != NULL नहीं।

<img width="1033" height="507" alt="image" src="https://github.com/user-attachments/assets/dd2eab9b-7f9e-4c96-828b-6ba09f228899" />

# 10. Get employees without a manager.

SELECT employee_id, first_name, last_name FROM employees WHERE manager_id IS NULL;

SELECT employee_id, first_name, last_name
→ ये columns result में दिखेंगे।
FROM employees
→ data employees table से लिया जाएगा।
WHERE manager_id IS NULL
→ केवल वही employees दिखेंगे जिनका manager assign नहीं है।
⚠️ SQL में NULL को check करने के लिए IS NULL use करते हैं।

<img width="1055" height="208" alt="image" src="https://github.com/user-attachments/assets/6b410ec3-d3db-43d9-92eb-7efb5fef4d7e" />

11.  # Retrieve employee names and salaries, PF 10% of salary, HRA 12% of Salary and Total Salary = Salary +HRA-PF.

यह एक SQL क्वेरी का सवाल है जिसमें आपको employee का नाम, salary, PF (10%), HRA (12%) और total salary निकालनी है।
मान लेते हैं कि आपकी table का नाम employees है और उसमें columns हैं: First_name , Salary 

name, salary

यह employee का नाम और उसकी basic salary दिखाता है।

2. salary * 0.10 AS PF
PF (Provident Fund) = salary का 10%
AS PF का मतलब है इस column का नाम PF रखना

👉 उदाहरण:
अगर salary = 10000
तो PF = 10000 × 0.10 = 1000

3. salary * 0.12 AS HRA
HRA (House Rent Allowance) = salary का 12%

👉 उदाहरण:
HRA = 10000 × 0.12 = 1200

4. salary + (salary * 0.12) - (salary * 0.10) AS Total_Salary
Total Salary = Salary + HRA − PF

SQL Query:

select first_name, salary, salary * 0.10 as PF, salary * 0.12 as HRA, salary + (salary * 0.12) - (salary * 0.10) as TOTAL_SALARY from employees;

<img width="1648" height="752" alt="image" src="https://github.com/user-attachments/assets/aa516ef6-af81-4b6b-a809-d38096f7e0bb" />

#  Select the employees whose last name start with ‘L’.


आपको उन employees को select करना है जिनका last name 'L' से शुरू होता है। इसके लिए SQL में LIKE operator का उपयोग किया जाता है।

✅ SQL Query:

    SELECT Last_name, salary FROM employees WHERE last_name LIKE 'L%';


🔹 LIKE 'L%' का मतलब:
L → नाम का पहला अक्षर L होना चाहिए
% → उसके बाद कुछ भी (कोई भी अक्षर, कितने भी)

<img width="930" height="260" alt="image" src="https://github.com/user-attachments/assets/f92fdfac-fa26-41a4-baf9-3256c23a7d86" />


#  Select job IDs from employees table.

आपको employees table से सिर्फ job IDs निकालनी हैं।

SQL Query:

SELECT job_id FROM employees;

🔹 SELECT job_id
यह column बताता है कि employee का job क्या है (जैसे: Manager, Clerk, Developer आदि)
🔹 FROM employees
यह बताता है कि data किस table से लेना है
<img width="319" height="534" alt="image" src="https://github.com/user-attachments/assets/938b195c-9685-44a4-aedd-7b76f042d05f" />

#  Find the employees in department 50.

आपको employees table में से उन employees को ढूंढना है जो department 50 में काम करते हैं।

✅ SQL Query:

SELECT first_name,department_id from  employees WHERE department_id = 50;

🔹 WHERE department_id = 50
यह condition लगाता है कि सिर्फ वही employees दिखें जिनका department_id 50 है।

<img width="834" height="334" alt="image" src="https://github.com/user-attachments/assets/44bbef72-7ac0-425a-a5cb-ce27e4f92203" />

#  List employees with first names starting with 'A'.

<img width="837" height="240" alt="image" src="https://github.com/user-attachments/assets/9235cf8f-2c6f-4380-8edd-889cde0a0c98" />

#  Display employees having First Name start with ‘P’ and working in department 80.

आपको ऐसे employees दिखाने हैं जिनका:

First Name ‘P’ से शुरू होता हो
और department 80 में काम करते हों
✅ SQL Query:

SELECT first_name FROM employees WHERE first_name LIKE 'P%' AND department_id = 80;

🔹 first_name LIKE 'P%'
इसका मतलब है कि employee का first name P से शुरू होना चाहिए

% का मतलब है आगे कुछ भी हो सकता है
🔹 department_id = 80

employee department 80 में होना चाहिए

🔹 AND

दोनों conditions एक साथ सही होनी चाहिए

<img width="1182" height="191" alt="image" src="https://github.com/user-attachments/assets/802ab0b0-2eea-4918-905e-278bdda3145e" />

##  Show the full name (first + last name) of each employee.

SQL QUERY :--     select first_name,last_name from employees;


<img width="542" height="207" alt="image" src="https://github.com/user-attachments/assets/3d7aa09a-1f88-4acd-b2b8-1454c553ac63" />
























