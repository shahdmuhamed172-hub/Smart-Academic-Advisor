# Smart Academic Advisor
## CF321 — Fundamentals of Artificial Intelligence
### Knowledge Representation and Reasoning — Project 2

## 1. Introduction
Smart Academic Advisor is an intelligent academic advising system that uses an OWL ontology and a description-logic reasoner to infer whether students satisfy modeled course prerequisites.

## 2. Problem Definition
Students need a clear way to identify courses for which they satisfy prerequisite requirements. The intended users are university students and academic advisors. The system represents students, courses, completed courses, and prerequisite relationships. It answers questions such as: “Who is eligible for Programming II?” and “Who is eligible for Artificial Intelligence?”

## 3. Ontology Design
The ontology contains the classes Person, Student, Course, ProgrammingCourse, AI_Course, QualifiedForProgrammingII, and QualifiedForAI. Student is a subclass of Person. ProgrammingCourse and AI_Course are subclasses of Course.

The object property `hasCompletedCourse` connects a student to a course they completed. The object property `hasPrerequisite` connects a course to its prerequisite.

The defined classes are:
- `QualifiedForProgrammingII ≡ Student AND (hasCompletedCourse value ProgrammingI)`
- `QualifiedForAI ≡ Student AND (hasCompletedCourse value ProgrammingII)`

These are OWL class equivalences, not manually assigned student labels.

## 4. Sample Knowledge Base
The sample individuals are Ahmed, Sara, and Omar, together with ProgrammingI, ProgrammingII, and ArtificialIntelligence. Ahmed completed ProgrammingI. Sara completed ProgrammingI and ProgrammingII. No completed-course fact is recorded for Omar.

## 5. Reasoning and Inference
After loading the ontology in Protégé and running HermiT, the reasoner should classify Ahmed and Sara as instances of QualifiedForProgrammingII, and Sara as an instance of QualifiedForAI.

For example:
- Entered facts: Ahmed is a Student; Ahmed hasCompletedCourse ProgrammingI.
- Logical definition: QualifiedForProgrammingII is equivalent to Student and hasCompletedCourse value ProgrammingI.
- Inferred result: Ahmed is an instance of QualifiedForProgrammingII.

## 6. Queries
The DL Query `QualifiedForProgrammingII` returns students inferred to be eligible for Programming II. The DL Query `QualifiedForAI` returns students inferred to be eligible for Artificial Intelligence. The query `Student and hasCompletedCourse value ProgrammingI` returns students with the modeled completion fact.

## 7. Testing
The project tests normal eligibility cases and a change case. First, run the reasoner with the original facts. Then remove Ahmed's completion of ProgrammingI and run the reasoner again. Ahmed should no longer be inferred as eligible for ProgrammingII.

Important: OWL uses the open-world assumption. If no completion fact is present, the system does not conclude that the student failed the course; it concludes only that eligibility has not been established by the available knowledge.

## 8. Conclusion
The project demonstrates how OWL class definitions and a reasoner can derive useful academic eligibility information from explicitly represented facts. The optional application provides a visible interface for trying different student completion records.
