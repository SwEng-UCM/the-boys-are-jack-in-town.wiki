For the "As a developer, I want to research the best possible UI for the game" issue ,
Currently, the game runs in the terminal. To improve user experience, we want to explore two UI approaches:
- Java Swing : A desktop-based graphical user interface
- HTML and Web technologies : A web-based front-end, possibly with JavaScript or frameworks
### ## _**1. Convert to a Java Swing GUI which is a desktop application **_
Java Swing is a built-in Java framework for creating graphical user interfaces (GUIs). Instead of using the console, you can display everything in windows with buttons, labels, and interactive elements.
sources and tutorial available : https://stackoverflow.com/questions/6000408/java-swing-element-transitions
https://www.reddit.com/r/javahelp/comments/33rc8d/converting_a_consolebased_program_into_a_guibased/?rdt=43519
https://www3.ntu.edu.sg/home/ehchua/programming/java/J4a_GUI.html?utm_source=chatgpt.com
basically we need to :  First, create a JFrame as the main window and use JLabels instead of System.out.println() to display text. Next, replace terminal inputs with JButtons for actions like "Hit" and "Stand," and use JPanels to organize components within the layout. Attach ActionListeners to handle button clicks, updating the game state dynamically. Finally, ensure the UI updates in real-time by modifying labels and panels instead of printing results to the console.
### _**2.Convert to a Web-Based UI (HTML, CSS, JavaScript)**_
Instead of running on a local desktop, you can make the game playable in a browser by creating a web-based UI.
sources : https://stackoverflow.com/questions/59548266/how-to-convert-a-java-console-application-to-a-full-stack-web-application-using?utm_source=chatgpt.com
https://www.youtube.com/watch?v=4-6gHsg2xpU
https://csharpforums.net/threads/convert-a-console-application-to-web-application.6306/
