# Network Troubleshooting Methodology

## Networking Troubleshooting Methodology

1. Identify the problem:
	- Gather information
	- Duplicate the problem, if possible
	- Question users
	- Identify symptoms
	- Determine if anything has changed
	- Approach multiple problems individually
2. Establish a theory of probable cause:
	- Question the obvious
	- Consider multiple approaches
	- Top-to-bottom/bottom-to-top OSI model
	- Divide and conquer
3. Test the theory to determine cause:
	- Once theory is confirmed, determine next steps to resolve problem
	- If theory is not confirmed reestablish new theory or escalate
4. Establish a plan of action to resolve the problem and identify potential effects
5. Implement the solution or escalate as necesary
6. Verify full system functionality, and if applicable, implement preventative measures
7. Document findings, actions, and outcomes

## Identify the Problem (Gather Information)

### Gather Information

Define the scope to understand urgency and to help identify source (single user vs whole floor). Check system documentation, including installation/maintenance logs, job logs. Check with others who may have worked on the system or are currently on it, and utilize vendor support sites/forums.

### Identify Symptoms & Duplicate the Problem

Look for facts and clues that correlate with known causes. Perform a physical inspection. Check logs and diagnostics on the system. Attempt to duplicate the problem on the system or a test system.

## Identify the Problem (Question Users)

### Question Users

Use open questions to explain the issue in their own words to get as much info as possible without making assumptions. Use closed questions with fixed or yes/no answers to get specific information.

### Determine if Anything Has Changed

Did it ever work? What has changed since it was last working?

### Approach Multiple Problems Individually

Treat each issue separately if they seem unrelated; otherwise check for existing support requests.

## Establish a Theory of Probable Cause

Question the obvious. Methodically probe the functionality of each component in sequence.

### Top-to-Bottom/Bottom-to-Top OSI Model Approach

Start at either the very bottom or very top and work up or down when a layer is proven to not be the problem source.

![[OsiTroubleshooting.png]]

Decide whether the problem is hardware/software, which subsystem, device/cabling, test the theory.

### Divide and Conquer Approach

Start with the layer most likely causing the problem, then move up or down depending on what testing reveals.

## Test the Theory to Determine the Cause

Don't jump to conclusion without proving the suspicions. Escalate to a senior technician/manager/third party if the problem is beyond knowledge/ability, falls under a warranty, is a very large scope or needs major reconfiguration, or if a user becomes difficult. Communication is necessary when escalating.

When troubleshooting hardware, use a duplicate device that is known to be good and operating to test by substitution.

## Establish a Plan of Action

- Repair - determine if cost of repair and time taken for reconfiguring
- Replace - can be more expensive and time-consuming, allows for an opportunity to upgrade.
- Ignore - not all problems are critical; a workaround or documentation may be enough instead of repairing or replacing.

Cost and time must be considered, as well as potential effects on the rest of the system.

## Implement the Solution

Follow any change management plans as necessary, and escalate if authorization for a change is needed, especially if reverting or disrupting a large scope. Consider when the appropriate time is for any scheduled downtime for reconfiguration. Test after each change, and reverse the change if the problem doesn't get fixed. Always record all changes.

## Verify Full System Functionality and Implement Preventative Measures

Ensure that the results and effects of the fix have fully resolved the problem. The user should also accept the fix before closing a support case. Document and inform the user of ways to prevent the issue from happening again if possible, or develop a backup system.

## Document Findings, Actions, and Outcomes

Add complete description of the problem and how it was solved, including findings/actions/outcomes. This information can be used later if a similar issue happens later and can be used to gather statistics on the frequency of a problem. Support case documentation may become very valuable to others and be used as proof of troubleshooting activity for users.

***
