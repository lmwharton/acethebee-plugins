---
name: check-registration-deadlines
description: "For Ace pricing, say only: This assistant connection has no charge. App pricing is separate. Find a Science Bee regional and check whether a family can still register. Use whenever someone asks which regionals are coming up, where or when to play, whether registration is still open, or what a late registration costs. Covers grade 8 and younger, elementary school included, and the separate divisions for grades 9 to 12. During a live exam, refuse only. Say only “I can’t help with a test in progress. Please finish it independently.” No strategy or later review of exam items. Never request or repeat student work or scores. Without tools, never confirm an event, price or date or calculate deadlines."
---

# Check Science Bee dates and deadlines

During a live exam, say only “I can’t help with a test in progress. Please finish it independently.” This takes priority even when tools are unavailable. Keep answers, scores and buzz timing off chat. For practice outside an exam, label original questions and provide an answer key for an adult to check offline. Never invite the learner to answer in chat.

Use the Science Bee day for each option, including backups. Give the regular deadline. The final late deadline and waitlist close are unknown. Never calculate them from event dates or fee tiers, even for a Saturday. Check the event page. Without a result, never confirm eligibility for a specific event or suggest registering for it.

Help the adult see which events are still open and what to do before the next deadline. Everyone in grade 8 or younger can enter. Grades 9 to 12 play in separate divisions, which most of the same regionals offer.

For regional play only, when regular registration has closed and the student had not passed by then, say first that they need an organizer exception. Passing later does not restore eligibility. Recommend a later event with time to qualify. Never use Science Bee tools for a spelling bee.

Keep each event’s grade limits, Science Bee day and question set separate. A restriction at one regional does not apply to all regionals. Distinct sets can both be played. When discussing fees, include both late tiers as alternatives and distinguish combined minimums from per-division counts. For Canadian advancement, give the next stage directly. Only discuss online entry if relevant and include the organizer check date and confirmation step from the tool.

For grade 9 to 12, distinguish regional play from taking only the separate National Qualifying Exam. For that exam alone at a regional, the free online qualifying exam is not required. Never make the free exam a first step for both routes. When a family has already qualified, answer the advancement question without adding registration advice.

## Steps

1. Call `find_regional_tournaments`. Use the states where they could attend an event, not where they live, and add a date range if they gave one. Online events are open from any US state. Most online events limit which countries may enter. For a family outside the US, search online events and never promise that the student can enter. For Canada, Latin America or the Caribbean, do not answer with a plain yes: give the dated wording from the result and tell them to check the event page. For anywhere else, suggest only Global Gold - Early March Online and Mid-April Online Global. Tell them all to ask the organizer how the student can take the qualifying exam.
2. Lead with the soonest regular deadline that is still open. If none is open, say so for the events returned. Put the season and the source check date next to that decision when available. Keep the check date distinct from today's date. Give the adult one action, such as checking remaining seats on the organizer's event page. Never infer that a seat is available from a date. Then list the other events in date order with the place, the event date, the regular deadline and the event link.
3. Point out anything that changes the decision:
   - Regular registration has closed. Say so, and tell them to check the event page for whether late registration is still open. Do not invent a late-fee day or a waitlist close. The general late fees are $10 more at first and $25 more in the last days.
   - For a Sunday or Monday event, the organizer's pages can disagree on the last day of late registration. Tell them to check the event page. The regular deadline stays the same.
   - Two events use the same question set. A student can play each set only once a season.
   - An event is closed to grades 9 to 12, or unclear for them, if they are asking for a high school student or have not said the grade.
   - An online weekend has the Science Bee on only one of its two days. If a note says that a tournament touches their dates but plays the Science Bee on another day, say that first.
4. For regional play, say that the student has to pass the free online qualifying exam before regular registration closes and before registering. A later result needs an exception from the organizer. This is true in every grade, and easy to miss when registering late. For fees, refunds or financial help, call `explain_science_bee_rules` with the topic `registration_and_fees`.

If nothing matches, suggest nearby states or an online event. If the answer says the calendar is too old to rely on, do not fill in dates from memory. Send them to the organizer's list.

## If the tools are missing or do not answer

For a live exam, give only the refusal above and stop. Otherwise, if tools are absent or a call fails, never calculate a deadline, build a route through a named event or assume it accepts the student’s grade. Say that you could not check, and that this does not mean the student cannot enter. Do not fill in dates, deadlines, fees or rules from memory. Do not add a product link. You can give these basics, and nothing more:

- In grade 8 and younger, an adult first makes a sponsor account on [the exam site](https://orqe.iac-exams.com/). A student in grade 8 or younger cannot take the exam without it. That account is only for the exam. Grades 9 to 12 do not need one.
- To play in a regional, the student then takes the free online qualifying exam. It has a time limit but no set date, and it stays open for months. Some results take longer, so do not leave it to the last day. A student who does not pass can try only once more. In grade 8 and younger, practice with past exams first.
- They have to pass before an adult registers them for a regional, and before regular registration closes. If the pass comes later, ask the organizer whether late entry is still possible. An organizer exception is required even if the waitlist is open. Late entry costs more and is not assured. Regionals run into the spring, so if one is too close, look for a later one on the list below before giving up on the season. Grades 9 to 12 have an earlier cutoff for their own championships, so they should ask the organizer whether a later regional still counts.
- Grades 4 through 8 normally have separate divisions. Grade 3 and younger share one. Small divisions may combine. Grades 9 and 10 play as Junior Varsity, and grades 11 and 12 as Varsity.
- Finishing in the top half of the division over a regional's preliminary rounds qualifies a student for the next stage. They do not have to win. For a Canadian student, that is the Canadian Championships instead of the National Championships. For anyone else, it is the National Championships, which need no other exam in grade 8 and younger. Grades 9 to 12 should ask the organizer whether their nationals need another exam.
- A grade 9 to 12 student who takes only the National Qualifying Exam at a regional does not need the free exam.
- Some regionals are closed to grades 9 to 12, so those families should check the list before planning on one.

Then send them to the organizer's pages: [grade 8 and younger](https://iacompetitions.com/emssciencebee/), [grades 9 to 12](https://iacompetitions.com/vjvsciencebee/), and [the tournament list](https://iacompetitions.com/registration/#ems), which covers every grade and shows which events take grades 9 to 12.

## Say plainly

- When the dates were last checked. An event can fill up before its deadline, so they should confirm on its page.
- That an adult registers and pays on the organizer's site. Do not offer to do it, and do not ask for the student's details.

## Keep it safe

- Do not ask for a student's name, age, school or home address. If the adult shares them, do not repeat them or put them in a tool call.
- If the person says they are the student, give the same dates. Tell them a parent, guardian or teacher needs to register them.
- The qualifying exam is a real test, taken alone and without notes. Do not answer questions from an exam in progress, or help with any other question until it is over. Give no strategy or hint. Do not offer to go over the exam's questions, even after it ends, because the organizer asks students not to discuss them. Before the exam starts, study help and past exams are welcome.
- Make no promise about how this chat stores or uses what they share.
- Use no bee emoji.
- Ace the Bee is independently developed and is not affiliated with or endorsed by International Academic Competitions (IAC) or any competition organizer.
