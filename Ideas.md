This Wiki page is an informal collection of ideas (enhancements, new features, ...) for INLOOP.

### Add UI for Plagiarism Check

Currently, the plagiarism check is performed using Django management commands, i.e., on the command line.
It should be possible to control it using the browser.

### Refresh of the User Interface

INLOOP's UI looks a little bit outdated, and pale. Especially the welcome view which displays the table looks rather unwelcoming. But, the task text and the submission results could be displayed in a more compact and more colorful way as well. Ideas and mockups welcome!

### Integration of Static Analysis Tools

In addition to the binary "failed"/"not failed" test outcomes, it would be nice if students could achieve a score or a grade based on the *quality* of their code. In the domain of Java, tools such as Checkstyle, SpotBugs and PMD can be used for this purpose.

E.g., if a student violates the coding standards completely, he would be greeted with a big red "F". A good quality solution, on the other hand, receives a green "A". And if 100% is achieved, "A+". It should be possible to skip these checks on a per-task (or per-category) basis, because complete beginners should not get too negative feedback for their first coding attempts.

Gradually, we may even regard solutions with code quality below a certain grade (maybe "D"?) as failed.

### Online Code Editor

Online code editor with syntax highlighting (e.g., using ace.js), with no need to select files from the local computer anymore.

### Generic Single Sign On Support

Support Single Sign On (SSO) in addition to the default Django user backend. In particular, support for Shibboleth would be appreciated.

### Automate Deployment Instructions with Configuration Management

Currently, the deployment manual is in text form, and every step has to be performed manually. The setup could be automated with a configuration management system such as [Ansible](http://docs.ansible.com/ansible/latest/index.html).

### Statistics

Intended as a "looking glass" and for the purpose of (scientific) evaluation, it would be nice to have a statistics module.

Non-exhaustive list of what could be measured:

- Activity
- Passed solutions per user
- How many trials for a successful solution
- Most difficult tasks

### Optional Task Parts

Exclude certain parts of a task (e.g., a bonus task) under certain conditions. Example for Ant and Java: exclude compiling and executing a unit test file such as `BonusTaskTest.java`.

### Floating Pubdates and Deadlines

- Regard pubdate as a "timedelta with constraints"
- Dynamic deadlines per category
- Examples: `$term_start plus 1 week`, `monday 12:00, $term_start plus 2 weeks`
- Parse using https://github.com/vlasovskikh/funcparserlib and https://github.com/sighingnow/parsec.py.