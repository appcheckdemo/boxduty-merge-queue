# BoxDuty merge queue qualification

GitHub runs the same required check on pull requests and merge groups targeting main.
The workflow checks out the event commit, verifies its ancestry, and compares the
merge group SHA and ref with the checked-out candidate on a BoxDuty runner.

A pull request adding the empty file `reject-in-queue` exercises rejection.
It passes the PR check and fails only when GitHub tests the queued group.

A passing group lands on main after GitHub verifies its temporary merge commit.
