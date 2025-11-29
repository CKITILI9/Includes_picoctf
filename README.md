#Includes_picoctf
- This challenge teaches us how frontend resources like HTML, CSS, and JavaScript can reveal sensitive information.
---



#Steps Taken
- Launched the picoctf game
- A new web page opened with the following content, and a "Say hello" button: 
  - On Includes
  - Many programming languages and other computer files have a directive, often called include (sometimes copy or import), that causes the contents of a second file to be inserted into the original file. These included files are called copybooks or header files. They are often used to define the physical layout of program data, pieces of procedural code and/or forward declarations while promoting encapsulation and the reuse of code.
  - Source: Wikipedia on Include directive
  Say hello

- The 'Say hello' button wasn't doing anything significant.
- So I opened developer tools, and reloaded the webpage to see the request on the network tab.
- Found two requests: script.js and styles.css
- Opened their source codes, and found part of the flag scattered in script.js and styles.css
---



#The Takeaway
- Placing/hiding sensitive information on frontend files is not advisable.
- Frontend files include JavaScript, HTML, CSS.
- These files are public since they run on a website.
- Thus, anyone can access them and they can be viewed.
---



#Flag
- picoCTF{[REDACTED]}
