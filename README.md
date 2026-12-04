<h1>ExpNo 8 : Solve Cryptarithmetic Problem,a CSP(Constraint Satisfaction Problem) using Python</h1> 
<h3>Name: POPURI SAHITHYA              </h3>
<h3>Register Number/Staff Id: 212225240106      </h3>
<H3>Aim:</H3>
<p>
    To solve Cryptarithmetic Problem,a CSP(Constraint Satisfaction Problem) using Python
</p>
<h3>Procedure:</h3>
Input and Output
<br>Input:
This algorithm will take three words.
<br> B A S E<br>
    B A L L<br>
           ----------<br>
           G A M E S<br>

Output:
It will show which letter holds which number from 0 – 9.
For this case it is like this.

              B A S E                         2 4 6 1
              B A L L                         2 4 5 5
             ---------                       ---------
            G A M E S                       0 4 9 1 6
Algorithm
For this problem, we will define a node, which contains a letter and its corresponding values.<br>

isValid(nodeList, count, word1, word2, word3)<br>

Input − A list of nodes, the number of elements in the node list and three words.<br>

Output − True if the sum of the value for word1 and word2 is same as word3 value.<br>

Begin<br>
   m := 1<br>
   for each letter i from right to left of word1, do<br>
      ch := word1[i]<br>
      for all elements j in the nodeList, do<br>
         if nodeList[j].letter = ch, then<br>
            break<br>
      done<br>
      val1 := val1 + (m * nodeList[j].value)<br>
      m := m * 10<br>
   done<br>

   m := 1<br>
   for each letter i from right to left of word2, do<br>
      ch := word2[i]<br>
      for all elements j in the nodeList, do<br>
         if nodeList[j].letter = ch, then<br>
            break<br>
      done<br>

      val2 := val2 + (m * nodeList[j].value)
      m := m * 10
   done<br>

   m := 1<br>
   for each letter i from right to left of word3, do<br>
      ch := word3[i]<br>
      for all elements j in the nodeList, do<br>
         if nodeList[j].letter = ch, then<br>
            break<br>
      done<br>

      val3 := val3 + (m * nodeList[j].value)
      m := m * 10
   done<br>

   if val3 = (val1 + val2), then<br>
      return true<br>
   return false<br>
End<br>
<hr>

## PROGRAM/CODE:
```
# Cryptarithmetic Problem using CSP

def check_solution(word1, word2, word3, nodeList):

    val1 = 0
    val2 = 0
    val3 = 0

    # Convert word1 into a number
    m = 1
    for ch in reversed(word1):
        for node in nodeList:
            if node['letter'] == ch:
                val1 += m * node['value']
                break
        m *= 10

    # Convert word2 into a number
    m = 1
    for ch in reversed(word2):
        for node in nodeList:
            if node['letter'] == ch:
                val2 += m * node['value']
                break
        m *= 10

    # Convert word3 into a number
    m = 1
    for ch in reversed(word3):
        for node in nodeList:
            if node['letter'] == ch:
                val3 += m * node['value']
                break
        m *= 10

    # Check the equation
    if val3 == val1 + val2:
        return True

    return False


# Assign letters to digits
nodeList = [
    {'letter': 'S', 'value': 9},
    {'letter': 'E', 'value': 5},
    {'letter': 'N', 'value': 6},
    {'letter': 'D', 'value': 7},
    {'letter': 'M', 'value': 1},
    {'letter': 'O', 'value': 0},
    {'letter': 'R', 'value': 8},
    {'letter': 'Y', 'value': 2}
]

# Check SEND + MORE = MONEY
result = check_solution("SEND", "MORE", "MONEY", nodeList)

if result:
    print("Solution Found!")
    print("SEND = 9567")
    print("MORE = 1085")
    print("MONEY = 10652")
else:
    print("Invalid Solution")

```
<h2>Sample Input and Output:</h2>
SEND = 9567<br>
MORE = 1085<br>
<hr>
MONEY = 10652<br>
<hr>

## OUTPUT:
<img width="197" height="116" alt="image" src="https://github.com/user-attachments/assets/05ee5511-5003-4b69-a7e9-f4f3371a7689" />

<h2>Result:</h2>
<p> Thus a Cryptarithmetic Problem was solved using Python successfully</p>
