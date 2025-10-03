# FSM Generator
<img width="1897" height="871" alt="image" src="https://github.com/user-attachments/assets/ba19b778-c4eb-46ce-b742-c4a30ccbfd04" />

FSM Generator is a web application that allows you to generate finite state machines (FSM) / Deterministic Finite Automata (DFA) from regular expressions. You can generate random regular expressions to test the application.

FSM Generator offers two ways of generating FSMs: static and interactive. The static option generates a static image of the FSM and allows you to download it in high resolution. The interactive option generates a dynamic FSM using viz network within a canvas, allowing you to drag and move nodes.

For both options, a panel displays information about the number of states and the number of acceptance states, as well as a table of states.

## Libraries Used

FSM Generator was developed using pure JavaScript and HTML, with the following libraries:

- [Viz](https://github.com/mdaines/viz.js/): a JavaScript library for rendering Graphviz graphs.
- [Noam](https://github.com/izuzak/noam): a JavaScript library for working with formal languages, grammars, and automata.

## Credits

This project uses ideas and inspiration from [FSM Generator by Ralo](https://ralo-dev.github.io/FSM-Generator/).

