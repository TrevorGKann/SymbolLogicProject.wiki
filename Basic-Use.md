In this repository, is a runner file with a main method that has a while true loop that constantly asks for new sentences or looks for a help menu request. This is a sample of what the truth tree can do but in reality I don't know what else would be done with it. When you boot it up it will prompt the user with the following:<br>
`Java Truth Table Parser:`<br>
`please enter a logical expression below for a Truth Table.`<br>
`enter a ? for help, ! for examples, or "exit" to exit`<br>
and the user can enter commands at the '>'. if they ask for help with '?', then it will print the help menu, and '!' will give some example commands. 

the user can also repeatedly enter well formed sentences and it will spit out truth tables for each sentence entered. each unique character is considered a unique sentence letter and each sentence is parsed separately from every other sentence. This means that if you enter 'A&B', then entering 'A|C' will be the same as entering 'D|C', as the A's are not considered to be the same, no memory is stored of past sentence letters. 
