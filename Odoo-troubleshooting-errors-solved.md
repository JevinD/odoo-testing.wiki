AssertionError: Element odoo has extra content: record, line 5: Deprecated/ miss spelled tag/attribute or Forgot a closing tag.
1.  Comment out view files in manifest to locate which file it is in.
2.  Once located comment all code but first record. run odoo check for errors.
3.  If no errors uncomment next record. Repeat until error occurs.
4.  remove possible deprecated tags/attribute in that record to determine cause.
5.  Use FIXME in a comment with the tag/model/attribute to comeback to the problem 