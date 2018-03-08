This Wiki page is an informal collection of ideas (enhancements, new features, ...) for INLOOP.

### Refresh of the user interface

INLOOP's UI looks a little bit outdated, and pale. Especially the welcome view which displays the table looks rather unwelcoming. But, the task text and the submission results could be displayed in a more compact and more colorful way as well. Ideas and mockups welcome!

### Integration of static analysis tools

In addition to the binary "failed"/"not failed" test outcomes, it would be nice if students could achieve a score or a grade based on the *quality* of their code. In the domain of Java, tools such as Checkstyle, SpotBugs and PMD can be used for this purpose.

E.g., if a student violates the coding standards completely, he would be greeted with a big red "F". A good quality solution, on the other hand, receives a green "A". And if 100% is achieved, "A+". It should be possible to skip these checks on a per-task (or per-category) basis, because complete beginners should not get too negative feedback for their first coding attempts.

Gradually, we may even regard solutions with code quality below a certain grade (maybe "D"?) as failed.

### Online code editor

Online code editor with syntax highlighting (e.g., using ace.js), with no need to select files from the local computer anymore.

### Statistics

Intended as a "looking glass" and for the purpose of (scientific) evaluation, it would be nice to have a statistics module.

Non-exhaustive list of what could be measured:

- Activity
- Passed solutions per user
- How many trials for a successful solution
- Most difficult tasks

### Optional task parts

Exclude certain parts of a task (e.g., a bonus task) under certain conditions. Example for Ant and Java: exclude compiling and executing a unit test file such as `BonusTaskTest.java`.

### Floating pubdates and deadlines

- Regard pubdate as a "timedelta with constraints"
- Dynamic deadlines per category
- Examples: `$term_start plus 1 week`, `monday 12:00, $term_start plus 2 weeks`
- Parse using https://github.com/vlasovskikh/funcparserlib and https://github.com/sighingnow/parsec.py.