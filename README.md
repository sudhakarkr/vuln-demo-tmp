# vuln-demo

A deliberately vulnerable throwaway repo to exercise the AI vulnerability-management
platform end to end. It pins `lodash@4.17.4`, which Trivy flags (prototype pollution,
ReDoS, command injection — CVE-2019-10744, CVE-2020-8203, CVE-2021-23337, …), all
fixed by bumping to 4.17.21. `npm test` just loads lodash so validation passes after
the bump.
