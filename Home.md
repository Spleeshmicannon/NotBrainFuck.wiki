# Welcome to the NotBrainFuck wiki!
This is a kind of tutorial for how to use NotBrainFuck. I'll explain how to use NotBrainFuck in more detail than I did in the readme.

## The Basics
Well, to start lets look at how brainfuck works. A brainfuck programmer imagines an array of integers like below.

[0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0...]

Each 'cell' as they are often called is initially equal to 0. The starting cell is the first one meaning the the '<' cannot be used initially without getting some kind of crash or error. The cells value can be increased and decreased with '+' and '-'. 

It goes up in zeroes and is an 8 bit integer in my interpreter and in the original (i.e. a *char* in c). Keeping this in mind, I wouldn't go above 127 with each cell since thats all a char variable was really made for in c 
 -- *feel free to correct me if I'm wrong about this*. If you want to have more versatile ints then just edit my code and change the char of out[5000] or out.array (for in developement) to an int array instead.

The other operators/symbols available are the '[' and ']' which are used for what is essentailly a *while(cell pointed to at the beginning of loop != 0)* loop. This is what makes the language actually tolerable in my opinion.

### More coming soon! I promise. I just don't have a lot of time for this stuff on my hands