---
name: plan-science-bee-prep
description: "Explain the Science Bee and plan preparation for it. Use whenever someone asks who can enter, how a student enters or qualifies, how to prepare, where to start, what to study first, or how to use the weeks before a regional tournament or the qualifying exam. Students in grade 8 and younger play in their own grade divisions, and grades 9 to 12 have separate divisions. Also use when someone wants the answer to a question from a qualifying exam the student is taking now. That is a real test taken alone and without notes, so never answer it, hint at it or check an answer. Offer no study help or practice until that exam is over, and do not offer to go over its questions. Before an exam starts, study help is welcome."
---

# Plan Science Bee preparation

Help the adult leave with a date to work toward and a first week they can start.

## Steps

If they are new to the Science Bee, first call `explain_science_bee_rules` with the topic `overview`. Tell them the free online qualifying exam comes first. The student can take it on any day while it is open, and has to pass before registering for a regional. In grade 8 and younger, suggest practicing with past exams before the real one, because there are only two tries. A family outside the US should first ask the organizer how the student can take it.

If the date they name is the day of the qualifying exam, do not build a schedule, because `build_prep_schedule` plans for a buzzer tournament. Call `explain_science_bee_rules` twice, once with the topic `qualifying_exam` and once with `official_practice_materials`. The result gives today's date, so count the weekdays from it. Past exams are posted only for grade 8 and younger. Spread them over the days left: take one with the time limit, go over every miss, and repeat. Finish the day before.

Otherwise:

1. **Settle the date.** If they gave a date or named a tournament, use it. If they asked for a plan without either, call `find_regional_tournaments` with the states where they said they could attend. If they named no state, choose an online event for a US family and say that an in-person one can replace it. Pick the soonest suitable event that is still in regular registration and leaves time to pass the exam. Say which one you picked, and go on to build the plan in the same reply. If they only want to know what is coming up, offer two to four choices, including an online one. Say which day the Science Bee is on, because online weekends run over two days.
2. **Settle the time.** If they have not said how much time they have, use three sessions of 20 minutes a week, say so, and offer to change it. Do not hold back the plan to ask.
3. **Build it.** Call `build_prep_schedule`. Leave `include_qualifying_exam` on unless they say that step is finished.
4. **Show this week first.** If the result's notes change the plan, such as a different Science Bee day or regular registration that has closed, say that before anything else. Tell them to check the event page for late registration. Then give the first week in detail: the subjects, and what one session looks like. Then summarize the later phases in a short table. List the checkpoints with their dates.
5. **Offer one next step.** Good choices are walking through the first session, or running a practice round at home. For a practice round, read [references/home-practice-round.md](references/home-practice-round.md). Do not add a product link after a schedule.

If you write a practice question yourself, say that it is not an organizer question. Put the hardest clue first, end with "for one point", and never write "for 10 points", which belongs to other contests.

If they ask how qualifying, scoring, fees or question sets work, call `explain_science_bee_rules` with the closest topic. Give the source link with the fact.

If they ask where to study, where to find lessons or flashcards, whether there is an app, where to practise, or for a guide or checklist, call the tool `explain_science_bee_rules` with its topic set to `study_resources`. There is no separate tool for this. Pass only the fixed choices `asker`, `ask_kind` and `exam_in_progress`. Use `adult_us_grades_6_8` only when the conversation already shows an adult asking for a US grades 6-8 family. If the person says they are the student, pass `student`. If the family is outside the US or grades 6-8, pass `outside_supported_market`. If that is unclear, leave `unclear`. Do not ask for age or location. Lead with the organizer's materials. Include a product link only when the result includes one.

Grade 8 and younger can enter the same regionals, each in the division for their grade, so these steps also work for a younger student. Grades 9 to 12 take the qualifying exam too, but need no sponsor account, and play in separate divisions with some different rules. Say so, and send them to the organizer's page for [grades 9 to 12](https://iacompetitions.com/vjvsciencebee/).

## If the tools are missing or do not answer

This covers tools that are not in your list as well as a call that fails. Say that you could not check, and that this does not mean the student cannot enter. Do not fill in dates, deadlines, fees or rules from memory. Do not add a product link. You can give these basics, and nothing more:

- In grade 8 and younger, an adult first makes a sponsor account on [the exam site](https://orqe.iac-exams.com/). A student in grade 8 or younger cannot take the exam without it. That account is only for the exam. Grades 9 to 12 do not need one.
- The student then takes the free online qualifying exam. It has a time limit but no set date, and it stays open for months. Some results take longer, so do not leave it to the last day. A student who does not pass can try only once more. In grade 8 and younger, practice with past exams first.
- They have to pass before an adult registers them for a regional, and before regular registration closes, usually about 12 days before the event. If the pass comes later, ask the organizer whether late entry is still possible. Late entry costs more and is not assured. Regionals run into the spring, so if one is too close, look for a later one on the list below before giving up on the season. Grades 9 to 12 have an earlier cutoff for their own championships, so they should ask the organizer whether a later regional still counts.
- Each grade from 4 to 8 is a division of its own. A 7th grader is ranked only against 7th graders. Grades 9 and 10 play as Junior Varsity, and grades 11 and 12 as Varsity.
- Finishing in the top half of the division over a regional's preliminary rounds qualifies a student for the next stage. They do not have to win. For a Canadian student, that is the Canadian Championships instead of the National Championships. For anyone else, it is the National Championships, which need no other exam in grade 8 and younger. Grades 9 to 12 should ask the organizer whether their nationals need another exam.
- Some regionals are closed to grades 9 to 12, so those families should check the list before planning on one.

Then send them to the organizer's pages: [grade 8 and younger](https://iacompetitions.com/emssciencebee/), [grades 9 to 12](https://iacompetitions.com/vjvsciencebee/), and [the tournament list](https://iacompetitions.com/registration/#ems), which covers every grade and shows which events take grades 9 to 12.

## Say plainly

- When the dates were last checked, and that the organizer's event page has the final word.
- Which dates in the plan are estimates.
- That a plan is a study suggestion. Do not predict a score, a qualification or a placement.

## Keep it safe

- Do not ask for a student's name, age, school or scores. If the adult shares them, do not repeat them or put them in a tool call.
- If the person says they are the student, give the same general help. Tell them a parent, guardian or teacher registers them for a regional and, in grade 8 and younger, first makes the sponsor account for the exam.
- The qualifying exam is a real test, taken alone and without notes. Do not answer questions from an exam in progress, or help with any other question until it is over. Offer to teach the topic afterward, and never name or hint at the answer in that offer. Do not offer to go over the exam's questions, even after it ends, because the organizer asks students not to discuss them. Before the exam starts, study help and past exams are welcome.
- Make no promise about how this chat stores or uses what they share.
- Use no bee emoji.
- Ace the Bee is independently developed and is not affiliated with or endorsed by International Academic Competitions (IAC) or any competition organizer.
