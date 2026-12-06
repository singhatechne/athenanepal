# Athena prototype: research and content boundaries

## Consultancy CRM sample, 6 December 2026
- Replaced the header’s Student portal entry with Management CRM, opening the management view in `home.html#management`. The separate student-facing demo remains reachable from the CRM and footer.
- Eight management views: overview; walk-ins/enquiries; student records; admissions (table and board); payments/invoices; follow-ups; university enrolments; reports.
- Eight wholly fictional student profiles include contact/guardian details, academics, study preferences, document checklist, application references/stages, counsellor assignments, service balances, university/campus records, accommodation, arrival, progress and internal notes. Fictional contact numbers and example.com addresses are used. The records are not Athena’s real clients and are not inferred from student posts.
- NPR consultancy service sample: invoices 405,000; recorded paid 235,000; outstanding 170,000. Separate illustrative student-reported institution payments total INR 400,000. Currency totals are not combined. Consultancy fees are fictional CRM examples and are unrelated to the advertised university package data.
- Sample interactions create a walk-in, assign a counsellor/update application stage, change document-review status, add notes, mark follow-ups complete, record a positive service payment within the outstanding invoice balance, and display a clearly watermarked sample receipt. None writes to a server, sends communication, uploads files, creates a real invoice or transfers money. All management data and changes reset on reload. Only the pre-existing language/shortlist settings use browser storage.
- Dropdown fix: removed per-item close timers that could close a newly entered panel; use one shared cancellable timer, header/panel pointer boundaries, keyboard focus retention, a 320 ms exit delay, outside-click and Escape dismissal, and a desktop hover bridge. Tablet navigation collapses at 1020 px to prevent the longer CRM header from overflowing.
- Implementation stays inline in home.html; index.html is unchanged.

## Homepage refinement, 6 December 2026
- Replaced placeholder wordmark in header/footer with the existing `Athena Consultancy logo Hor.png` asset, also used in the welcome enquiry popup.
- Added the poster’s named Rathinam Technical Campus (Coimbatore), Galgotias College (Greater Noida), CMRIT (Bengaluru), Noida International University (Greater Noida), MM(DU) (Mullana/Ambala), IEM (Kolkata), BMSCE, Dr. Ambedkar Institute of Technology, Cambridge Institute of Technology and NMIT (Bengaluru). Their fees, partnership status and live intakes are not invented. Cambridge’s exact campus should be confirmed against the poster; the official page was not accessible through the browsing tool.
- Official discovery references: https://rtc.ac.in/ ; https://galgotiacollege.edu/ ; https://www.cmrit.ac.in/ ; https://niu.edu.in/ ; https://www.mmumullana.org/ ; https://iem.edu.in/ ; https://bmsce.ac.in/ ; https://www.drait.edu.in/ ; https://engg.cambridge.edu.in/ ; https://nmit.ac.in/ . Institutional names/cities were checked where accessible. NMIT’s academic structure is left for current verification because old and newer official pages describe different affiliation states.
- Added nine featured institution cards and a linked directory matching the readable institutions in the supplied poster. The small unreadable emblem in the poster was not assigned an invented institution identity.
- Galgotias authentic college logo: https://galgotiacollege.edu/public/uploads/all/1851/galgotia-college-logo.png . Existing local Rathinam and Sona logos reused.
- The reference site https://singhatechne.github.io/scif1/ was inspected through its HTML because the web reader could not access it. Adapted the general full-width dropdown overview behavior; no site code/content copied.
- Student highlight sources: CMRIT official homepage announcement for Chinmayi M. Kashyap’s seven VTU gold medals; Acharya official homepage news headline about AIT women’s baseball champions and men’s runners-up; Galgotias College official homepage alumni feature for Ashutosh Dwivedi, Indian Navy Sub-Lieutenant. These are expressly institution-reported examples, not Athena-client/alumni claims. No student consent, individual counselling history or unrelated success outcome is implied. Exact event dates were not supplied and have not been invented.
- General illustrative images were downloaded from Unsplash into `learning-ai.jpg`, `learning-data.jpg`, `learning-health.jpg`, `learning-business.jpg`, `student-academic.jpg`, `student-sports.jpg`. They illustrate subject areas and do not depict the named students. Source photo IDs: `1555949963-aa79dcee981c`, `1558494949-ef010cbdcc31`, `1576091160399-112ba8d25d1d`, `1521737711867-e3b97375f902`, `1523580494863-6f3031224c94`, `1461896836934-ffe607ba8211` respectively, hosted on images.unsplash.com.
- Popup opens only on initial homepage load and closes after 3 seconds unless the user clicks, types or changes a field. Interacting cancels its timer. Native dialog supplies focus containment and Escape dismissal. It prepares a WhatsApp message for explicit review/sending; it does not submit a real enquiry or save personal information.
- Added accessible keyboard/click mobile dropdown controls, hover previews on desktop, scroll reveals with a reduced-motion fallback, 12 FAQs, topic overview dialogs and academic/sport/career filters.

Reviewed 5 December 2026 (Asia/Kathmandu).

## Supplied text supersedes archive as the main content source
The user subsequently provided copied Facebook captions in an attachment headed “STUDY NURSING IN INDIA”. The prototype now uses this supplied text as the primary source. Raw text is retained in `athena-supplied-posts.txt`; deduplicated lines in `athena-post-excerpts.txt`. Relative timestamps and timestamps lacking years have not been assigned invented dates.

The curated dataset contains Chandigarh University (Mohali), Vel Tech, KPRIET, SRMIST Tiruchirappalli, SRMIST Ramapuram, SRM University–AP, Mahendra Engineering College, and nine Bengaluru nursing institutions. Three further college profiles come from the old Athena site and official college sources. All 33 course/package groups from the supplied captions are represented, including Oxford BSc Nursing, the SRM Trichy GNM package, and expired Ramapuram packages. Highest salary, ranking and accreditation numbers remain attributed post claims. Admission criteria not stated in the source are not invented.

The supplied November caption repeats the Vel Tech packages. The Chandigarh caption lists total INR packages excluding hostel: CSE 678,000; AI/ML 818,000; Data Science/Cyber 758,000; IT/Civil/Aerospace 638,000; BBA 438,000; MBA 384,000; BCA/BSc CS 398,000; Pharmacy 678,000. Mahendra states four years including hostel for INR 500,000 and annual instalments of INR 125,000. KPRIET advertises INR 800,000 including hostel. SRM Trichy computing INR 1,000,000/core INR 800,000 with AC hostel; GNM INR 600,000 with no explicit hostel inclusion. Ramapuram historical computing INR 1,200,000/core INR 1,000,000 with AC hostel; explicit deadlines of 31 May and 20 September 2026 have expired. SRM AP computing INR 1,200,000/core INR 1,100,000 with AC hostel. These are not annual tuition amounts.

## Final visual assets
- Hero: existing workspace `happystudent.png`, illustrative student visual, not a university testimonial.
- Acharya campus: https://www.acharya.ac.in/assets/img/hero-campus-800.webp (official aerial photograph with 120 Acres overlay).
- Chandigarh campus: https://mma.prnewswire.com/media/2272217/Campus_of_Chandigarh_University.jpg?p=twitter (university press-release image).
- KPRIET campus: https://www.kpriet.ac.in/asset/frontend/images/general/sdg/goal-16.jpg (official source).
- Vel Tech photograph: https://webfiles.amrita.edu/2022/12/iqac-vice-addresses-nep-symposium-veltech-06.jpg (Amrita university news photograph).
- SRM Tiruchirappalli: existing workspace AVIF; source ownership remains with original provider.
- Colleges without an accurately identified campus photo use a typographic card, rather than a different campus photograph. This is an intentional content gap for later asset curation.
- Earlier downloaded poster assets are research material and no longer used as campus photography in the page.

## Athena
- Original page supplied by owner: https://www.facebook.com/athenaeducationalconsultancy/ . Facebook returned an access block; the complete post history was not accessible.
- Accessible public post archive: https://www.schoolandcollegelistings.com/NP/Kathmandu/248309018696083/Athena-Int%27l-Educational-Consultancy-Pvt-Ltd . This is a third-party mirror, not a direct Facebook verification.
- Official existing site: https://athenaeduconsultancy.com/ . Used for named colleges, course families, contact email and office locations. Its broad ranking/partnership claims and inconsistent course durations were not carried forward as verified facts.
- https://www.athenaeduconsultancy.com/contact
- https://www.athenaeduconsultancy.com/content-view/about-us

## Accessible caption extraction
17 October 2026: Vel Tech, Chennai; advertised 2026–27 packages: CSE/specializations INR 895,000 including hostel; Civil, Biomedical, Aeronautical, EEE, ECE, Biotechnology, Mechanical and IT INR 695,000 including hostel; BBA and MBA INR 450,000 including hostel. Package duration, room/meal terms, exclusions and current availability require written confirmation. Caption claims about placement guarantees are intentionally not presented as promises.

17 October 2026: Bangalore nursing fee list (INR): B.Sc. Nursing: Akash 1,213,000; RV 1,250,000; Sparsh 1,250,000; Vydehi 1,375,000; Ikon 1,050,000; Noor 860,000; Medicare 860,000. GNM: Shree Siddaganga 490,000; Noor 390,000; Ikon 565,000; Medicare 380,000. Caption mentions INR 25,000 additional for university/eligibility/uniform. Scope of additional charges, duration and hostel inclusion require confirmation. These are advertised college fees, not verified annual tuition.

15 October 2026: an unspecified application deadline of 23 October 2026; now elapsed. It is not applied to any university because the caption does not identify the institution.

13 October 2026: caption reports students arrived at Chennai Institute of Technology. 17 October 2026: KPRIET international freshers event caption. Neither is used as evidence of an active intake.

## Official institution checks
- https://www.veltech.edu.in/ : official page advertises 2027 applications; schools, AI/ML, data science, cyber security, management and international relations. International eligibility and Nepal-specific package applicability are not confirmed by that status.
- https://www.citchennai.edu.in/ : industry labs, research, incubation, internships and exchanges.
- https://www.citchennai.edu.in/admission : 2026 admissions page and conditional scholarship information; no current Nepali fee quote verified.
- https://www.citchennai.edu.in/profile/awards-and-recognition : dated recognition history; no unsupported current numerical ranking added.
- https://www.acharya.ac.in/ and https://www.acharya.ac.in/acharya-institute-of-technology : Bengaluru campus, library, sports, global immersion, engineering institute. Institutional grouping is distinguished from university status.
- https://sece.ac.in/ : Coimbatore engineering/technology course list, AI/data science, cyber security, VLSI and industry centres.
- https://www.sonatech.ac.in/icelll-25/static_2/tools/file.pdf : 2025 brochure states NAAC A++ and Anna University affiliation. Accreditation is dated, not a guarantee for every programme.

## Images
- assets/acharya-campus.webp: https://www.acharya.ac.in/assets/img/institution-ait.webp
- assets/acharya-students.webp: https://www.acharya.ac.in/assets/img/1.webp
- assets/veltech-campus.jpg: https://www.veltech.edu.in/wp-content/uploads/2025/04/Slider_latest2.jpg
- Existing student and logo files reused from the workspace. These assets are for the design sample; source ownership is retained, reuse permission must be checked for production.

## Reference sites
https://www.aeccglobal.com/np and https://globalreachnepal.com/ were reviewed for destination discovery and counselling flows. https://www.idp.com/nepal/ was unavailable through the browsing tool.

## Prototype behavior
All views live in home.html, selected by URL hash. No backend, authentication, live application updates, document uploads, outgoing enquiry submission or external AI model is connected. Registration remains in memory only. An explicit action composes a WhatsApp enquiry for the user to review and send. No student personal information is saved in localStorage. Saved university IDs and language preference may be persisted locally. Management and tracker figures are sample data. The assistant searches the curated local knowledge base and identifies unavailable information.

Language options translate core navigation, hero and interface actions. Source material and detailed academic content remain English; complete professional translations remain a production task.
