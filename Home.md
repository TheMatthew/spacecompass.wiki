Welcome to the Spacecompass wiki!

The goal of this project is to better help find performance opportunities in Trace-Event based traces.

It is designed specifically for the FreeSpace 2 source code project (https://en.wikipedia.org/wiki/FreeSpace_2_Source_Code_Project)

At this moment, there are several views that can be used to find where your time is spent:

# Events table

This shows the raw events stream. It is very useful when using the search feature. Enter text in the top bar and press ctrl-enter. To remove the filter, click on the "x"

# Call stack view

This is a chrome "flame chart" it shows the state of the call stack.

# Flame Graph view

The is a true Flame Graph like those seen [here](http://www.brendangregg.com/flamegraphs.html). pro-tip: right click on an entry to "go to max" or min value.

# Statistics view

Statistics showing some basics. Can show how regular a function call is. pro-tip: right click on an entry to "go to max" or min value.

# Histogram

Basic histogram, in fs2 traces, it is interesting to find "dips" in the density.