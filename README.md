# Convert Teams and Zoom Transcripts to NVivo

This utility converts an automated transcript created by the online video conference services [Microsoft Teams](https://www.microsoft.com/en-gb/microsoft-teams/group-chat-software), [Zoom](https://zoom.us/), or OneDrive (undocumented feature for video) to support the popular qualitative analysis tool [NVivo](https://www.qsrinternational.com/nvivo-qualitative-data-analysis-software/home). It provides extra options so as to make coding and analysis as easy as possible.

See [the hosted pages on Github Pages](https://securityessentials.github.io/Teams2NVivo/index.html ) for instructions and usage.

## Offline use

Download or clone this repository before disconnecting from the network. Keep
`converter.html` and the `vendor` directory together, then open
`converter.html` directly in a modern browser. No server or internet connection
is needed for VTT or DOCX conversion. The output is saved as a local download.

The converter uses the included PizZip 3.1.1 library to read DOCX files; its
license is in `vendor/PIZZIP-LICENSE`. The local converter does not load
analytics or third-party scripts, and its content security policy blocks
network connections.
For sensitive transcripts, disable network access before opening the local
copy and use a trusted browser without untrusted extensions. Links to the
project website and issue tracker are not needed for conversion and may not
work offline; do not share sensitive transcripts in issue reports.
