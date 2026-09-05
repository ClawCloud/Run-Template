## LinkedGrow - Autonomous Agents That Find Your Clients on LinkedIn

LinkedGrow is an open source platform that turns LinkedIn prospecting into something that runs without you. You describe who you sell to, and an agent goes looking for those people where they already are, under a competitor's post, inside a search you trust, or among the people reacting to a topic you sell into. It reads each profile, scores the fit, sends the invitation, and once the person accepts it runs a short conversation in your name and hands you the ones who want to talk. The publishing side lives in the same dashboard, so the posts that build your reputation and the agents that mine it sit behind one login. Everything runs on your own instance under AGPL-3.0, which means the leads, the conversations and the LinkedIn credentials stay on infrastructure you control.

### Key Features

**Agents That Prospect on Their Own**

An agent is one LinkedIn account, one audience and its own dedicated address. You pick the job titles, the industries, the countries and the company sizes, then you pick where it looks and which buying moments count, such as a new job or a company hiring for the work you do. After that it runs inside the working hours you set.

**Profile Scoring Before Anything Is Sent**

Every profile the agent finds is scored against your targeting before an invitation goes out. The ones that do not fit are left alone, and the rest are worked through inside the daily limit set for that account. Each lead keeps the post or the search that produced it, so you always know where it came from.

**Conversations and a Reply Inbox**

Replies land in an inbox on the dashboard. The agent answers the ordinary questions itself and escalates anything that needs a person, with the whole thread attached, so nobody has to reconstruct what was already said.

**Publishing in Your Own Voice**

A generator writes a first draft trained on posts you already wrote, an editor scores the hook and the length before anything goes out, and a calendar hands each post to LinkedIn's own scheduler. Carousels and repurposing from existing material are included.

**Analytics LinkedIn Actually Showed**

Impressions, reactions, comments and reposts are read back off your own posts every few hours, and the follower count once a day. No number on that page is estimated or filled in from an industry average.

**An MCP Server With 26 Tools**

The whole product is also callable by your own assistant. Point Claude, Cursor or ChatGPT at the MCP endpoint with one key, then ask for your warmest leads or for next week's posts to be written and spaced out.

**No LinkedIn API, Deliberately**

LinkedIn has no API for reading a feed or sending a message, and the apps that automate it get revoked. LinkedGrow drives a real Chrome signed in to your own account instead, on one address reserved for that account, moving at a human pace.

**Bring Your Own AI Key**

The setup wizard asks for the AI key that runs the agents and the spending ceilings that cap it, so the model bill is yours, visible, and bounded by numbers you chose.

**One Wizard Instead of a Configuration File**

Nothing has to be prepared before the first start. The instance generates its own signing and encryption secrets, answers on whatever address you open, and asks for everything else at first login.

### Notice

The first account created administers the instance, and sign ups close once the setup wizard finishes. Create it immediately after deployment so nobody else can claim it.

Back up the config volume together with the database volume. It holds the encryption key this instance was built with, and without that exact key every stored LinkedIn password, two factor secret and API key in the database stays unreadable, with no recovery path.

Give the LinkedIn account a dedicated residential address through the proxy supplier the wizard asks for. A shared address is the fastest way to get an account restricted, and the agents are built around one address per account for that reason.

Use a long password on the first account and turn on two factor authentication. That login reaches the LinkedIn credentials of every connected account, so it is the most valuable door on the instance.

Keep the daily limits at their defaults for the first weeks. LinkedGrow ships a warm up envelope that raises the volume gradually, and overriding it upward on a cold account is what triggers restrictions.

Review the replies the agent handled on its own during the first days. The conversation model does the ordinary answers well, and reading them early is how you correct the targeting before it has spent a month on the wrong audience.
