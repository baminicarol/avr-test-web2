# Test key: Website 2 (Planted differences)

Agency: Alder Valley Resource Centre
Planted differences (exactly three):
1. Agency main phone (any page, footer). Listing 613-555-0142 / website 613-555-0143.
2. Site 1 hours (hours.html only). Listing closes 4:00 p.m. / website closes 5:00 p.m.
3. Program 1 intake (programs.html only). Listing "Walk in, no appointment needed." / website "Call to book an appointment before your first visit."

Note: the Program 1 intake difference also appears on Program 1's two program-at-site entries, because those entries are on programs.html.

## Agency

| Field | Value to enter in the 211 listing | Value on the website | Page it is on | Expected scanner result |
|---|---|---|---|---|
| name | Alder Valley Resource Centre | Alder Valley Resource Centre | index.html | match |
| phone | 613-555-0142 | 613-555-0143 | any page (footer) | difference |
| website | https://avr-test-web2.netlify.app | https://avr-test-web2.netlify.app | contact.html | match |
| email | bamin+avr-web2-main@icarol.com | bamin+avr-web2-main@icarol.com | contact.html | match |
| address | 418 Alder Street, Harrowgate, Ontario | 418 Alder Street, Harrowgate, Ontario | contact.html | match |
| hours | Monday to Friday, 9:00 a.m. to 4:30 p.m. | Monday to Friday, 9:00 a.m. to 4:30 p.m. | hours.html | match |
| description | Alder Valley Resource Centre is a community social-services agency serving families and adults across Harrowgate and the surrounding valley. We connect neighbours with food support, family programs, and referrals for income support. Our staff help each person find the right service and follow up until the need is met. | Alder Valley Resource Centre is a community social-services agency serving families and adults across Harrowgate and the surrounding valley. We connect neighbours with food support, family programs, and referrals for income support. Our staff help each person find the right service and follow up until the need is met. | index.html | match |
| eligibility | Any resident of Harrowgate or the surrounding valley may use the agency's services, regardless of income or background. Some programs have their own eligibility rules. | Any resident of Harrowgate or the surrounding valley may use the agency's services, regardless of income or background. Some programs have their own eligibility rules. | about.html | match |
| intake | To start, contact us by phone or visit Alder Valley Main Site during office hours for a short intake conversation. | To start, contact us by phone or visit Alder Valley Main Site during office hours for a short intake conversation. | about.html | match |
| documents | Bring photo identification and proof of address, such as a utility bill or lease. Bring any income documents you have, but do not delay your visit if you do not have them. | Bring photo identification and proof of address, such as a utility bill or lease. Bring any income documents you have, but do not delay your visit if you do not have them. | about.html | match |
| services | Food support, family programs, income support referrals, information and referral, and volunteer placements. | Food support, family programs, income support referrals, information and referral, and volunteer placements. | about.html | match |

## Site 1: Alder Valley Main Site

| Field | Value to enter in the 211 listing | Value on the website | Page it is on | Expected scanner result |
|---|---|---|---|---|
| name | Alder Valley Main Site | Alder Valley Main Site | locations.html | match |
| phone | 613-555-0151 | 613-555-0151 | locations.html | match |
| website | N/A | N/A | N/A | N/A |
| email | N/A | N/A | N/A | N/A |
| address | 418 Alder Street, Harrowgate, Ontario | 418 Alder Street, Harrowgate, Ontario | locations.html | match |
| hours | Monday to Friday, 9:00 a.m. to 4:00 p.m. | Monday to Friday, 9:00 a.m. to 5:00 p.m. | hours.html | difference |
| description | N/A | N/A | N/A | N/A |
| eligibility | N/A | N/A | N/A | N/A |
| intake | N/A | N/A | N/A | N/A |
| documents | N/A | N/A | N/A | N/A |
| services | N/A | N/A | N/A | N/A |

## Site 2: Eastbrook Branch

| Field | Value to enter in the 211 listing | Value on the website | Page it is on | Expected scanner result |
|---|---|---|---|---|
| name | Eastbrook Branch | Eastbrook Branch | locations.html | match |
| phone | 613-555-0167 | 613-555-0167 | locations.html | match |
| website | N/A | N/A | N/A | N/A |
| email | N/A | N/A | N/A | N/A |
| address | 77 Willow Crescent, Harrowgate, Ontario | 77 Willow Crescent, Harrowgate, Ontario | locations.html | match |
| hours | Tuesday and Thursday, 10:00 a.m. to 6:00 p.m. | Tuesday and Thursday, 10:00 a.m. to 6:00 p.m. | hours.html | match |
| description | N/A | N/A | N/A | N/A |
| eligibility | N/A | N/A | N/A | N/A |
| intake | N/A | N/A | N/A | N/A |
| documents | N/A | N/A | N/A | N/A |
| services | N/A | N/A | N/A | N/A |

## Program 1: Family Food Connect

| Field | Value to enter in the 211 listing | Value on the website | Page it is on | Expected scanner result |
|---|---|---|---|---|
| name | Family Food Connect | Family Food Connect | programs.html | match |
| phone | N/A | N/A | N/A | N/A |
| website | N/A | N/A | N/A | N/A |
| email | N/A | N/A | N/A | N/A |
| address | N/A | N/A | N/A | N/A |
| hours | Site 1: Monday to Friday, 9:30 a.m. to 12:00 p.m. Site 2: Tuesday and Thursday, 10:00 a.m. to 1:00 p.m. | Site 1: Monday to Friday, 9:30 a.m. to 12:00 p.m. Site 2: Tuesday and Thursday, 10:00 a.m. to 1:00 p.m. | programs.html | match |
| description | Family Food Connect provides a weekly grocery pantry and fresh produce pick-up for households facing food insecurity. Volunteers help families choose items that suit their needs. Households can pick up once each week. | Family Food Connect provides a weekly grocery pantry and fresh produce pick-up for households facing food insecurity. Volunteers help families choose items that suit their needs. Households can pick up once each week. | programs.html | match |
| eligibility | Households in the Harrowgate area who have difficulty affording groceries. No proof of income is required. | Households in the Harrowgate area who have difficulty affording groceries. No proof of income is required. | programs.html | match |
| intake | Walk in, no appointment needed. | Call to book an appointment before your first visit. | programs.html | difference |
| documents | Bring photo identification for one adult in the household. Bring a list of household members if you have one. | Bring photo identification for one adult in the household. Bring a list of household members if you have one. | programs.html | match |
| services | N/A | N/A | N/A | N/A |

## Program 2: Homework and Reading Club

| Field | Value to enter in the 211 listing | Value on the website | Page it is on | Expected scanner result |
|---|---|---|---|---|
| name | Homework and Reading Club | Homework and Reading Club | programs.html | match |
| phone | N/A | N/A | N/A | N/A |
| website | N/A | N/A | N/A | N/A |
| email | N/A | N/A | N/A | N/A |
| address | N/A | N/A | N/A | N/A |
| hours | Wednesday and Friday, 3:00 p.m. to 4:30 p.m. | Wednesday and Friday, 3:00 p.m. to 4:30 p.m. | programs.html | match |
| description | The Homework and Reading Club offers free homework help and reading time for children aged 6 to 12. Trained volunteers work with each child on school assignments and read together. Children attend with a parent or guardian's permission. | The Homework and Reading Club offers free homework help and reading time for children aged 6 to 12. Trained volunteers work with each child on school assignments and read together. Children attend with a parent or guardian's permission. | programs.html | match |
| eligibility | Children aged 6 to 12 whose parent or guardian lives in the Harrowgate area. | Children aged 6 to 12 whose parent or guardian lives in the Harrowgate area. | programs.html | match |
| intake | Register in person at Alder Valley Main Site with a parent or guardian. | Register in person at Alder Valley Main Site with a parent or guardian. | programs.html | match |
| documents | Bring the child's school name and the parent or guardian's photo identification. | Bring the child's school name and the parent or guardian's photo identification. | programs.html | match |
| services | N/A | N/A | N/A | N/A |

## Program 1 at Site 1: Family Food Connect at Alder Valley Main Site

| Field | Value to enter in the 211 listing | Value on the website | Page it is on | Expected scanner result |
|---|---|---|---|---|
| name | Family Food Connect at Alder Valley Main Site | Family Food Connect at Alder Valley Main Site | programs.html | match |
| phone | 613-555-0151 | 613-555-0151 | programs.html | match |
| website | N/A | N/A | N/A | N/A |
| email | N/A | N/A | N/A | N/A |
| address | 418 Alder Street, Harrowgate, Ontario | 418 Alder Street, Harrowgate, Ontario | programs.html | match |
| hours | Monday to Friday, 9:30 a.m. to 12:00 p.m. | Monday to Friday, 9:30 a.m. to 12:00 p.m. | programs.html | match |
| description | N/A | N/A | N/A | N/A |
| eligibility | N/A | N/A | N/A | N/A |
| intake | Walk in, no appointment needed. | Call to book an appointment before your first visit. | programs.html | difference |
| documents | N/A | N/A | N/A | N/A |
| services | N/A | N/A | N/A | N/A |

## Program 1 at Site 2: Family Food Connect at Eastbrook Branch

| Field | Value to enter in the 211 listing | Value on the website | Page it is on | Expected scanner result |
|---|---|---|---|---|
| name | Family Food Connect at Eastbrook Branch | Family Food Connect at Eastbrook Branch | programs.html | match |
| phone | 613-555-0167 | 613-555-0167 | programs.html | match |
| website | N/A | N/A | N/A | N/A |
| email | N/A | N/A | N/A | N/A |
| address | 77 Willow Crescent, Harrowgate, Ontario | 77 Willow Crescent, Harrowgate, Ontario | programs.html | match |
| hours | Tuesday and Thursday, 10:00 a.m. to 1:00 p.m. | Tuesday and Thursday, 10:00 a.m. to 1:00 p.m. | programs.html | match |
| description | N/A | N/A | N/A | N/A |
| eligibility | N/A | N/A | N/A | N/A |
| intake | Walk in, no appointment needed. | Call to book an appointment before your first visit. | programs.html | difference |
| documents | N/A | N/A | N/A | N/A |
| services | N/A | N/A | N/A | N/A |

## Program 2 at Site 1: Homework and Reading Club at Alder Valley Main Site

| Field | Value to enter in the 211 listing | Value on the website | Page it is on | Expected scanner result |
|---|---|---|---|---|
| name | Homework and Reading Club at Alder Valley Main Site | Homework and Reading Club at Alder Valley Main Site | programs.html | match |
| phone | 613-555-0151 | 613-555-0151 | programs.html | match |
| website | N/A | N/A | N/A | N/A |
| email | N/A | N/A | N/A | N/A |
| address | 418 Alder Street, Harrowgate, Ontario | 418 Alder Street, Harrowgate, Ontario | programs.html | match |
| hours | Wednesday and Friday, 3:00 p.m. to 4:30 p.m. | Wednesday and Friday, 3:00 p.m. to 4:30 p.m. | programs.html | match |
| description | N/A | N/A | N/A | N/A |
| eligibility | N/A | N/A | N/A | N/A |
| intake | Register in person at Alder Valley Main Site with a parent or guardian. | Register in person at Alder Valley Main Site with a parent or guardian. | programs.html | match |
| documents | N/A | N/A | N/A | N/A |
| services | N/A | N/A | N/A | N/A |
