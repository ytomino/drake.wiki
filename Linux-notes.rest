===========
Linux Notes
===========

This page is my memo about Linux.

O_SHLOCK and O_EXLOCK are missing
*********************************

TODO: Use ``flock``.

If ...

- The program calling ``Create``. (no locking at this time)
- Other process locks the same file.
- The program calling ``flock`` in ``Create``. (waiting)
- Other process writes something into the file. (size of the file > 0)
- Other process releases its lock.
- The program returns from ``flock``. (the locking is acquired)
- The program returns from ``Create``.

Size of the file > 0 after this sequence.
Is this illegal?
Should we call ``ftruncate`` after ``flock``?

