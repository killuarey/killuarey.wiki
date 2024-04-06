# Ticket rule

### Test case creation for new ticket

* Leave the test case on the ticket before testing locally as below instead of updating the Ad hoc sheet

```
1. Create the test case for the ticket that you are assigned
2. Leave a comment for the test case before testing in local env
※The test case should include "What to check”, “Expected result“ and “Test scenario"
※No need to update the Ad hoc sheet from v1.19.0
```

### Sprint

* Set Sprint when you move the ticket to “local in progress”

```
※Don't set the Sprint while the ticket is in "Request in review" or "Backlog"
※Move the ticket to “local in progress” when you start testing
```

### SP

* Set SP as below

```
- Normal ticket
1. Planning poker on the ticket
2. Decide SP at the meeting

- Bug/Fix ticket
*When it is not urgent
1. Planning poker on the ticket
2. Leader decides SP
*When it is urgent
Leader decides SP

※Once SP is set, it can't be changed
```

### Evidence

* Follow the rule below when taking a evidence

```
・ Each evidence should be 5 minuets at the longest
・ If it will be longer than 5 minuets, separate it at the appropriate timing
```

### Label rule

* Only Fix labels are used for the bug found in local, develop and staging env.
* Return labels are for the bug found by MGRs after QA staging test is done
* Bug labels are put only by the client
* TRG labels are put when the bug is MGR's responsibility

<img width="489" alt="スクリーンショット 2022-10-03 15 27 58" src="https://user-images.githubusercontent.com/100668259/193602875-bd05f219-4bdc-48c5-8951-b87f1fd02b62.png">

<br>
<br>
<br>

### Bug ticket creation during develop test

* Create only Issues when you find a bug while the Epic ticket is in "develop in review”

```
・ Leave the Epic ticket in "develop in review” and only create new Issue tickets
※No need to create a new Epic or move the ticket
※Create both Epic and Issue tickets when you find a bug during staging test as always
```
<br>
<br>
<br>

# Staging test rule

### Evidence

* Upload the evidence on the ticket

```
・ When you finish testing the bug ticket in staging env that was found during staging test,
also leave a comment on the epic ticket with your evidence
```
* Follow the rule below when taking a evidence

```
・ Each evidence should be 5 minuets at the longest
・ If it will be longer than 5 minuets, separate it at the appropriate timing
```


### Retaken evidence

* Things to be careful when you upload the retaken evidence

```
・ Upload your retaken evidence under the original evidence
・ Don’t delete the note by reviewers on Remarks field and your original evidence
※This is for when reviewers check your retaken evidence
※The target ratio of the retaken evidence in staging test is less than 5%
```

### When you have a question

* Follow the steps below when you have a question of specification during staging test

```
1. Share your question in the QA chat group as usual and try to figure out with the team at first
2. Then report it to managers in the group
3. Only if you can't figure out, ask managers for confirmation

-For example-
When you suspect a bug, first thing to do is to make a judgement in the team if it needs to be fixed
```




