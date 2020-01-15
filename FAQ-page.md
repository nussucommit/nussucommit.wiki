The FAQ page is a special page that is auto-generated from the `_data/faq.yml` file and uses the `faq` layout.

The actual page file is stored in the `pages` folder. That file should not be edited at all.

## Data file
Here is a snippet of the data file:
```
- title: About NUSSU commIT
  questions:
  - question: What is NUSSU commIT?
    answer:
    - line: NUSSU commIT is a CCA.
  - question: What does NUSSU commIT do?
    answer:
    - line: NUSSU commIT provides free training workshops each semester.
    - line: Additionally, we organise three major <a href="/events/">events</a> each academic year.
    - line: We are also in charge of handling <b>two</b> PC clusters in NUS.
  - question: NUSSU commIT is so AWESOME! How do I apply to join your team?
    answer:
    - line: Please go to our booth at the Student Life Fair (SLF).
```
The FAQ page is organised into sections and the section title is stored in the `title` attribute. Each section can have an unlimited number of questions, which are all stored in the `questions` attribute.

Each question must have the question text stored in the `question` attribute and an answer stored in the `answer` attribute. As answers can span multiple paragraphs, the `answer` attribute can take in an unlimited number of lines, which are each stored in the `line` attribute.

Some basic formatting are also supported, such as bold, italics and making links, directly using raw HTML. Please refer to the snippet above for some examples.

## Changing the formatting
If for some reason you would like to change the formatting of the page, you may do so using the `faq` layout file in the `_layouts` folder. The layout is based on the `simple-page` layout.