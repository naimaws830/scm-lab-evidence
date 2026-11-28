Question 1:
How do Issues and pull requests together support change control?

Answer:
An Issue explains why a change is needed and what needs to be completed. A Pull Request (PR) contains the proposed change, review, and links to the Issue, so the change can be traced from the code back to the original request.

Question 2: 
Why did the conflict in Part 4 happen, and how could a team reduce such conflicts?

Answer:
The conflict happened because branch-a and branch-b changed the same line in different ways, so Git not know which version to keep. To reduce conflicts, the team can pull the latest main before working, keep changes small, and communicate who is working on each file.

Question 3:
What would be lost if people merged straight into main without a pull request?

Answer:
Without a code review, mistakes could go directly into main without anyone checking them. The link to the Issue and review would also be missing, making it harder to know why the change was made, who checked it, and how to fix it later.