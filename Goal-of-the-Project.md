## Introduction to the Problem
We all know how important passwords are. And in the age of continuous attacks on online services with ever increasing sophistication with each increment, we obviously need a Password Manager. We have password managers built into almost every browser but they are not cross-compatbile (e.g. Passwords on Firefox won’t sync with the Edge browser). In addition, our passwords are not always limited to browsers either. You have a mobile app which wants you to login and password managers help you even there. On top of that, most of us use at least a couple browsers. Some of us have more than one machines. Even if we have a laptop, a smartphone and a tablet with each device having at least two browsers, you need about 4 installations at a minimum. Most password managers charge you a premium for that multi-device feature.

If you look at the architecture of most password managers though, the server just acts as a sync or backup server. In other words, the server stays dumb while the client does the heavy lifting. From password suggestions to auto-filling forms and sometimes even encrypting the password content is done on the client and the data is sent to the server.

But wait, if the server is just acting as a storage box which can sync to multiple clients, what’s wrong with using Google Drive or Dropbox? Don’t we already use them to sync our content?

## Why do we need KeySmith?
Password managers shouldn’t be intimidating nor should they be a black box. After all, they store some of the most critical and personal information that can grant access to your most private (or work) life.

The vision for KeySmith is to let anyone peek at the engine of the software which promises to manage your security while providing the sync features across the board using the solutions that we already use - our favorite cloud solutions. This gives the control back to you. The passwords (and any other secure content) are encrypted on the client and are sent back to the cloud only in the encrypted format so your cloud provider never knows your password in plaintext!

## Functional Goals of KeySmith

- Biometric Auth where available, especially on phone
- Auto-tagging with smart search (chaining multiple tags)
- Strong password suggestions with controls over output (phrases, alphanumeric, random etc.)
- Zero on-boarding (No UI tutorial required)
- Presence on as many platforms as possible (mobile apps, desktop apps, browser plugins)