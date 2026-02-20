#       Part A: The Critical Distinction
##      Write down your honest answers:
###     How have you used AI for coding so far?
-   I have used AI as a learning amplifier in the sense that when i see a queation i try to understand what it requires of me first, i use AI to study about the concepts involved in the problem and by doing so, i get to learn better and implement what i have learnt to solve my problems by myself.
###     Do you ask AI for solutions before trying yourself?
-   Never. The first thing i do when i come across a problem is to first of all apply the fifteen minute rule by trying to identify what i am supposed to do in fifteen minutes. By doing so, i get to break my problems into the smallest of pieces and try solving them by myself. 
###     Can you explain code you've submitted without AI's help?
-   Yes. Since i try to solve my problems by myself, i get to understand how everything works and so i don't need the help of AI to submit my code.
###     What would happen if AI was suddenly unavailable during an exam or interview?
-   I would freeze if i had been reliant on AI, but given the fact that i don't rely on AI, i would try my best and if possible, would crack my questions without the help of AI and properly solve them very well.
##      Identify your current pattern: Which learner are you now?
###     Learner A: "AI is my answer generator"
-    Asks: "Write a function that does X"
-    Copies code without reading carefully
-    Moves on once it works
-    Cannot explain how the code works
###     Learner B: "AI is my learning amplifier"
-    Attempts the problem first
-    Asks: "Why does this approach work? What are the trade-offs?"
-    Tests understanding by explaining concepts
-    Uses AI to explore deeper, not to avoid thinking
####  My pattern is learner B that uses AI as a lerning amplifier
##      Write a brief paragraph: Where are you now, and where do you want to be?
-   I am currently in the position whereby i still need to visit some fundamentals and basics before attempting my problems. However, i want to improve in such a way that i won't need to visit the fundamentals before handling my problems, all i should do is look at my problems, decompose them and solve them.
# Part B:       The Wrong Way vs. The Right Way
##     Challenge: Implement a simple function to check if a string is a palindrome.
###    Track A — The Wrong Way (observe but DO NOT do this):
-   Immediately ask AI for the function
-   Copy the code
-   Test it, submit it, move on
-   Why this fails: You learn nothing, can't handle variations, can't explain your code, and train yourself to be dependent.
###     Track B — The Right Way (DO THIS): 
####    Step 1: Attempt independently
#####   Write pseudocode for a palindrome check
DEFINE a function that takes a word as in input
    INITIALIZE pointers to check through the word from left to right 
    WHILE comparing from left to right:
        IF any later on the left hand is not the same with one on the right:
            RETURN false

        COUNT forward from the left
        COUNT backward from the right

    RETURN true
#####       Implement your solution in Python
BEGIN
```python
def check_palindrome(word)
    # initialize pointers to check through the word from left to right
    left = 0
    right = len(word) - 1
    # while comparing from left to right:
    while left < right:
        # if any character on the left != to the correspnding one on the right
        if word[left] != word[right]
            # return false
            return False
        
        # counting forward from left and backward from right  
        left += 1
        right -= 1
    # return true
    return True
    ## Test examples
examples = ["racecar", "hello", "A man a plan a canal Panama"]
for words in examples:
    result = check_palindrome(words)
    print(f"{result} {words}")
```
END
####     Step 2: Strategic AI use After you have a working solution, ask AI:
#####   "I wrote a function to check palindromes. Here's my approach: [paste YOUR code]
######  What's the time complexity?
-   The time complexity i used in my palindrome is the linear time complexity **O(n)**
######  What edge cases am I missing?
-   Punctuations
-   The function is also case sensitive in such a way that it doesn't consider any word that contains a capital letter as a palindrome even though the word might be one
-   Empty spaces 
######  Alternatives and trade-offs?
-       I could also perform the same operation of checking through a word and identifying if it's a palindrome by just reversing the word and going through it once again.
######  How does it perform on very long strings?"
-   Because my function uses O(n) extra memory while running in O(n) time. On a really long string, memory allocation becomes a greater constraint than CPU time.
####    Step 3: Reflection
#####   What did you learn by struggling first?
-   By struggling to solve the problem myself, i got to explore alot on the basics that are involved with dealing with strings, and i also understood alot of things about python.
#####   How is your understanding different than if you'd just asked for the solution?
-   My understanding is different in the sense that if i had asked AI for the answer, i would not have understood how strings are manipulated in python as well as other fundamentals in python.
#####   Can you now implement similar functions (reverse a string, find duplicates) without AI?
-   Yes. In fact, I believe I can do that way better now and i would be able to do that without the help of AI.
#####   What mental model did you build?
-   I built a model that takes a word into consideration and checks through it returning the results to me as to if its a palindrome or not. I simply did this by using two pointers to loop through the word and give me the answer.
#       Part C: Testing Your Understanding
-   Ignore spaces and punctuation
-   Make it case-insensitive
-   Return the position where the string stops being a palindrome (if not a palindrome)
##      Modifications
BEGIN
```python

def Check(s):

    cleaned_char = []
    original_positions = []

    for index, char in enumerate(s):

        if char.isalnum():
            cleaned_char.append(char.lower())
            original_positions.append(index)

    left = 0
    right = len(cleaned_char) - 1

    while left < right:

        if cleaned_char[left] != cleaned_char[right]:
            return original_positions[left]

        left += 1
        right -= 1

    return True

examples = ["racecar", "hello", "A man a plan a canal Panama"]
for word in examples:
    result = Check(word)
    print(f"{word} {result}")

END
```
##      Then use AI strategically: "I modified my palindrome function to handle these cases: [show your modifications] Did I miss any edge cases? How could I make this more efficient?"
###     Edge cases I might have missed
-   Empty string
-   String with no alphanumeric characters
-   Unicode edge cases
-   Single valid character
###     How to make it more efficient
-   More Efficient Version (O(1) Space)
BEGIN
```python
def Check(s):
    left = 0
    right = len(s) - 1

    while left < right:
        while left < right and not s[left].isalnum():
            left += 1
        while left < right and not s[right].isalnum():
            right -= 1

        if s[left].lower() != s[right].lower():
            return False, left

        left += 1
        right -= 1

    return True

examples = ["racecar", "hello", "A man a plan a canal Panama"]
for word in examples:
    result = Check(word)
    print(f"{word} {result}")
```
END
###     Why This Is Better and more efficient
-   Still runs on O(n) time
-   Now runs on O(1) space
-   No extra arrays used
-   Stops earlier if mismatch appears early
#       Part D: The Fairness Contract
####    I will use AI when:
-   After I've attempted a problem for at least 20 minutes
-   To understand why my solution works/doesn't
-   To explore alternatives after I have a working solution
-   To check for the possible edge cases my program might ommit
-   To identify similar problems for me to solve and develope myself
####    I will NOT use AI when:
-   I haven't tried the problem myself
-   I'm taking an assessment or test
-   I need to build fundamentals
-   I haven't fully understood the problem
####    I know I'm using AI fairly when:
-   I can explain my code without looking at AI's responsey
-   I could solve similar problems without AI
-   I feel more confident in my abilities
-   [add your rules]
####    Sign and date this contract.
#####   Name
-   Ayande David Terngu
#####   Date
-   18/02/2026
#       Part E: Real-World Scenario Analysis
###     Interview: "Explain how you'd implement a caching system." If you always relied on AI, can you answer?
-   Given the condition that i have always been reliant on AI, i wouldn't be able to completely implement the caching system without errors because i haven't focused on studying and understanding what an actual caching system is.
###     Production bug at 2 AM: AI is unavailable. Can you debug code you don't fully understand?
-   Well, if i had been reliant on AI, i wouldn't be able to do that. But if i have actaully used AI fairly, i should be able to attempt atleast.
###     New tech with little documentation: If you never learned to read docs and experiment, what happens?
-   I would be clueless. Because i haven't done right by my self by learning and using AI properly.
###     Write a paragraph: How does using AI fairly now prepare you for these scenarios?
-   The fair use or the ethical use of AI would always prepare me not to dependent on it's existence as i would also be able to handle my problems without obtaining help or answers from it. So i would be fully prepare to face whatever situation that comes up. 
#       Part F: Building Irreplaceable Skills
##      Rate yourself 1–5 and write an improvement plan for your lowest area:
###     Problem decomposition
-   Rating: 3/5
-   Improvement plan:
###     Systems thinking
-   Rating: 3/5
###     Critical evaluation
-   Rating: 2/5
###     Debugging mindset
-   Rating: 3/5
###     Conceptual understanding (the "why")
-   Rating: 2/5
###     Improvement plan:
####    The skill is Problem decomposition
-   I would improve at this by purposely breaking all my problems into clear written steps before attempting coding. I'll consistently split my solutions into smaller functions, and reflect after solving to identify the main subproblems I have handled.
##      Action plan: 3 specific actions this week to improve it without outsourcing thinking to AI.
-   I would source for problems that would help enhance my ability to break down problems very well   
-   I would break such a problem into it's basic parts that i can understand. I would make sure the parts are actually connected to the problem.
-   I would try to tackle the tiny problems i earlier broke down into basic forms and after that, I am confident that I would be able to crack the whole problem.  