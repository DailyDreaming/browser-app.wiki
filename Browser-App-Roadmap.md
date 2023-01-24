Current goals:
 - Docker image of the Genome Browser built that works in Terra/Leonardo.
 - Native DRS resolution of VCF/TBI and CRAM/CRAI in hgCustom working.
 - Resolve issues (see below).
 - Improve performance (see below).
 - Security (see below).
 - Maintainance plan (see below).

Issues:
 - Images on browser front page have truncated/broken links (only in Leonardo; these work locally).
 - Better error messages for users (401 should warn unauthorized; 404 not found) using DRS.
 - Cannot test credentials directly on Leonardo currently.  Terra team wants us to proxy usage by spinning up an instance with Helm and our own service account in our own Google account.
   - Credentials would have to be located at a public URL with their current API design.
 - Cannot SSH or get terminal access into a browser App in Leonardo currently.
 - How do we share logs between the browser and leonardo teams?

Performance:
 - Time to load and display DRS VCF/TBI in hgCustom.
   - East Coast vs. West Coast?
 - Time to load and display DRS CRAM/CRAI in hgCustom.
   - East Coast vs. West Coast?
 - Time to load and display normally.
   - East Coast vs. West Coast?
 - Minimal build with hg19 and hg38 is enough?
 - How many files needed to populate cramCache?

Security:
 - Third party App guidelines from the Broad: https://docs.google.com/document/d/1wZg9aGLPtDZBOfoNZfdNLMvDBMQW2nlc .
 - Static Code Analysis.
 - Quay.io(?) docker image scan.
 - Clay is spearheading this and may wish to add more.

[Maintenance] Docker image build:
  - Needs to be hosted in Google's GCR.  Which Google account?
  - Who maintains?
    - Preferably at least two people with write access to the docker repo / Google account (one person as a back-up).
    - Someone from the browser team?
  - A new docker build will be:
    - Every 3 weeks.
    - Automated and pushed to a staging version.
    - Automated minimal testing of the hgCustom CGI on the CLI.
    - Manual testing and then a manual push to a production version?
  - Who tests?
    - Someone from the browser team?

Future:
 - Other schema, like GS:// and S3:// bucket paths would be straight forward to add with the current implementation.


Epic created in Jira: https://ucsc-cgl.atlassian.net/browse/TLP-2684
