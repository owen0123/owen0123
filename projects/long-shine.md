# LONG SHINE 2026

The International Student Film Festival at the Bangkok Art and Culture Centre needed a way for an audience sitting in the auditorium to vote from their phones. I built the web app for the festival’s four screening programs, each with four films.

## One vote per program

An attendee signs in with Google and selects a film in the current program. PostgreSQL enforces a unique combination of account and program, so tapping twice or submitting from a second tab cannot add a second vote. Comments are separate from that choice. Attendees can edit feedback on the film they voted for or review another film in the same program.

## From the auditorium to the final report

Organizers can open, extend or close voting for a screening as the schedule changes. A results view receives live updates from Supabase and displays the winning film for the selected program. For the post-event report, the app generates an Excel workbook with a festival overview and one sheet per program.

![Winner display with a fictional film in Program 1](../assets/long-shine-results.png)

*Preview of the actual results component using a fictional film and sample data.*

**Built with** Next.js, React, PostgreSQL, Supabase Auth and Realtime, and SheetJS.
