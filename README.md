# Smart-List-Filter-Rebuilder
📌 Overview
This Python program separates numbers and specific strings from a mixed list. It also counts how many numbers and strings are present and reverses the numbers list if the roll number is even.

⚙️ How It Works


A list named data contains both integers and strings.


The program loops through each element:


If the element is "python" or "loop", it is stored in a strings list.


Otherwise, it is stored in a numbers list.




It keeps count of numbers and strings.


If the roll_no is even, the numbers list is reversed manually.



📥 Input
roll_no = 617
data = [10, "python", 25, "loop", 45]


📤 Output
Numbers list: [10, 25, 45]
Strings list: ['python', 'loop']
Total numbers: 3
Total strings: 2

(Numbers list would be reversed if roll number was even.)

🧠 Logic Used


for loop for iteration


if-else condition for type filtering


Modulus operator % to check even/odd roll number


Reverse traversal using index loop



🎯 Learning Outcome
This program demonstrates how to separate data types from a list, count elements, and apply conditional logic like reversing a list based on a condition.

If you want, I can also make a short version README or a GitHub-style README with badges and sections for submission.
