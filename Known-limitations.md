Almost everything this integration reads has been checked against a real account. The open points below are data the test account simply hasn't had yet. For some of them, the field names come from other open-source Librus clients' documentation of the API (see [Acknowledgments](https://github.com/MichalZaniewicz/ha-librus-synergia#acknowledgments)); no code was copied from those projects.

**Waiting for real data:**
- **Semester and year grades, proposed and final:** the fields are in Librus's grade data and these grades are left out of averages and streaks, but none have been issued yet. The first semester ends on 2027-01-31.
- **Point grades:** the sensor and attributes are in place, but the field names come from another client's reading of the API; no point grade has been seen on a real account (the test school has them off).
- **A rejected absence justification:** handled, but only accepted ones have been seen live.
- **Behaviour grade on a points scale:** the classic scale (wz, bdb, db, popr, ndp, ng) is confirmed on a real account; the points variant some schools use has not been seen yet.
- **Grade corrections ("poprawy"):** the link from a correction to the grade it replaces comes from another client's reading of the API; no correction has appeared on the test account yet.
- **Substitutions on a kindergarten account:** only the ordinary planned entry type has been seen, so a substitution currently shows twice, both entries marked as a substitution. The diagnostics file's `kindergarten` section lists the entry types and field shapes (no names or ids) - attaching it to an issue is what's needed to fix this.

**Deliberately not supported:**
- **Virtual classes.** The client can fetch them, but nothing references a virtual-class id, so no entity uses them.

**Never tested on purpose:**
- **A wrong password.** To avoid tripping Librus's abuse protection on a real family's account, it was never tried. "Invalid credentials" is inferred from the shape of the login response.

For the full, endpoint-by-endpoint picture, see the [unofficial Librus API notes](https://michalzaniewicz.github.io/librus-synergia/) in the librus-synergia library. If you see something that contradicts them, please open an issue with what you saw (redact personal data first).
