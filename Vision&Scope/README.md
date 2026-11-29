## Problem

#### Every month, about 600 new clients leave before the bank checks their passport. The check takes 2-3 days because managers do it by hand. Clients also send passport photos by normal email, and this is not safe.

## Goal

#### The passport check takes less than 1 hour. Less than 20% of clients drop out (now 40%).

## Users and stakeholders

#### New client - wants to open an account quickly.

- **Manager** - wants to check only doubtful cases.
- **Compliance officer** - wants every check to follow the rules.
- **Data protection officer** - wants passport data to be safe.
- **BaFin (regulator)** - checks that the bank follows the law.

## Vision

#### For new clients who want to open an account quickkly, QuickCheck is an online passport check that takes less than 1 hour instead of 2-3 days.

## In scope

- The client uploads a passport photo and a selfie.
- The system checks the photo quality.
- The system compares the passport data with the registration form.
- The system checks the expiry date.
- The system compares the face on the selfie with the passport photo.
- The system checks the client against sanctions lists.
- The manager reviews only doubtful cases.\_
- The client gets a notification with the result.\_
- The bank stores the check results.

## Out of scope

#### ID cards, passports from other countries, problems with the registration form.

## Assumptions

#### The client has a smartphone with a camera.

## Constraints

#### Only German passports. The system must follow GDPR and German anti-money laundering law.
