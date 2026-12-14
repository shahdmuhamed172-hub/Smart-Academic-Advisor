# Smart Academic Advisor — CF321 Project 2

## 1. Project idea
Smart Academic Advisor is a knowledge-based academic advising system. It uses an OWL ontology to represent students, courses, completed courses, and course prerequisites. A description-logic reasoner infers course eligibility from facts in the ontology.

**Intended users:** university students and academic advisors.

**Problem:** students may not know whether they have completed the prerequisite needed for a course.

**Main question:** which students are eligible for Programming II, and which students are eligible for Artificial Intelligence?

## 2. How the inference works
The ontology contains these logical class definitions:

- `QualifiedForProgrammingII ≡ Student AND (hasCompletedCourse value ProgrammingI)`
- `QualifiedForAI ≡ Student AND (hasCompletedCourse value ProgrammingII)`

The project asserts that Ahmed completed Programming I, Sara completed Programming I and Programming II, and Omar has no completed-course fact in the sample data.

The ontology does **not** directly assert that Ahmed or Sara belongs to an eligibility class. The reasoner should infer:
- Ahmed and Sara are instances of `QualifiedForProgrammingII`.
- Sara is an instance of `QualifiedForAI`.

Under OWL's open-world assumption, Omar is not inferred to be eligible, but this does not prove that Omar failed the prerequisite. It only means the ontology has no fact establishing completion.

## 3. Ontology contents
### Classes
- `Person`
- `Student` (subclass of Person)
- `Course`
- `ProgrammingCourse` (subclass of Course)
- `AI_Course` (subclass of Course)
- `QualifiedForProgrammingII` (defined class)
- `QualifiedForAI` (defined class)

### Object properties
- `hasCompletedCourse`: Student → Course
- `hasPrerequisite`: Course → Course

### Individuals
- Students: Ahmed, Sara, Omar
- Courses: ProgrammingI, ProgrammingII, ArtificialIntelligence

## 4. Open and run in Protégé
1. Install Protégé Desktop.
2. Open `SmartAcademicAdvisor.owl`.
3. In the **Reasoner** menu, select **HermiT** (or another OWL 2 DL reasoner supported by your Protégé version).
4. Choose **Start reasoner**.
5. Open the **Individuals by class** view or inspect the inferred types of Ahmed, Sara, and Omar.
6. Confirm that Ahmed and Sara are inferred under `QualifiedForProgrammingII`, and Sara under `QualifiedForAI`.
7. For a live change test, remove Ahmed's `hasCompletedCourse ProgrammingI` assertion from the ontology, run the reasoner again, and confirm Ahmed is no longer inferred under `QualifiedForProgrammingII`. Save a copy before changing the original.

## 5. DL Query examples
Use the DL Query tab after starting the reasoner:

| Query | What it answers |
|---|---|
| `QualifiedForProgrammingII` | Which individuals are eligible for Programming II? |
| `QualifiedForAI` | Which individuals are eligible for Artificial Intelligence? |
| `Student and hasCompletedCourse value ProgrammingI` | Which students are recorded as having completed Programming I? |
| `ProgrammingCourse` | Which individuals are programming courses? |

## 6. Test cases
See `test_cases.csv`. The key test is the change test: remove Ahmed's Programming I completion fact and rerun the reasoner. His inferred membership in `QualifiedForProgrammingII` should disappear.

## 7. Optional application (Creativity Bonus)
`app.py` is a small Streamlit interface. It loads the OWL file, lets the demonstrator choose a student and completed courses, runs the Owlready2 reasoner, and displays eligibility inferred from the ontology's class axioms.

### Run the application
Python 3.10+ and Java are recommended.

```bash
pip install -r requirements.txt
streamlit run app.py
```

If the reasoner cannot start, use the Protégé demonstration steps above. The OWL ontology remains the required core deliverable.

## 8. Deliverables
- `SmartAcademicAdvisor.owl` — OWL ontology
- `sample_data.csv` — sample student/course facts
- `queries.sparql` — optional SPARQL examples for asserted data
- `test_cases.csv` — input, expected result, and reasoner result to verify
- `app.py` and `requirements.txt` — optional application
- `Project_Report.md` — report draft
