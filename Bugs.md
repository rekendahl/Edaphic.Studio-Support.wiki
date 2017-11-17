# Having issues?

We love to hear about any issued you are having with Edaphic.Studio. Please file them on the issues page. We try our best to incorporate all bugs into our regression testing. If you can help format your bugs, it helps us.

One tip when you find an issue is to create a new SystemVerilog scratch file (`Ctrl+Shift+Alt+Insert`) and replicate the issue with the generic code. Once you have replicated the problem, please include it in your issue report.

The bugs in priority order:
1. Crashes
2. False syntax error indications
3. Missed syntax error indications
4. Resolve not working
5. Rename missing instances
6. Formatting
7. Bad error messages

We also love to hear suggestions for annotating code.
Below are some suggestions for what to provide with each bug report


## Resolve issues

First, determine if the issue is within a file or across files.

## In file resolve issue
If it is within file, please provide what does not work using the following format:

```SystemVerilog
        module mod(input foo);
                       //X
        endmodule

        module main();
            tri1 x;
            mod mod(.foo(x));

            initial force mod.foo = 1;
                             //^
        endmodule
```

Where `//^` means where the cursor is located (on the line above) and `//X` means the expected cursor location after the resolve. 
If you use this format, we can more quickly recreate the issue, fix it and put it into regression and push a fix to you.

## Cross file resolve:

```SystemVerilog
       //- main.sv
       `include "child.sv"
       module main;
          child child();
        //^ child.sv
       endmodule


       //- child.sv
       module child;
       endmodule
```

Where `//^ child.sv` indicates both cursor location and the expected file to move to. And `//- <file>` created the file names