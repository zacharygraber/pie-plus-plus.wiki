# PIE++ Wiki

Welcome to the PIE++ wiki! The purpose of this documentation is to provide short tutorials, implementation details, and guides for contributing to the project. 

### A Brief History
PIE (Personnel Information Environment) is a tool used internally by Indiana University's UITS Technology Center Consulting department for a variety of purposes including inventory tracking, human resources, and documentation. Though it is generally *very* useful, it has always lacked some key features that interest our staff. 

Former Consultant Supervisor [Brian Funk](https://github.com/brianfunk3) conceived a Data Analytics Team--a voluntary organization of TCC staff who play around with various pieces of data from regular operations. This led to conclusions with useful insights; for example, estimating average traffic in computer labs, which can be used to inform staffing decisions. The primary issue at hand, though, is that PIE has no faculties for exporting such data, so Brian created [PIEthon](https://github.com/brianfunk3/PIEthon) (a portmanteau of "PIE" and "Python"). PIEthon worked well for some time; it was a GUI-based Python application that used Selenium to pull PIE data. Naturally, though, Brian eventually moved on from TCC and the project was mostly abandoned. 

Although another staff member [Alexander Mervar](https://github.com/alexandermervar) made an attempt at reviving PIEthon (with a [forked project](https://github.com/alexandermervar/PIEthon)) not much progress was made. Currently there is no well-support build of the application.

From the ashes of PIEthon, PIE++ was born. 

### General Objectives
The purpose of PIE++ is to simplify people's jobs and to provide a better quality of life for the PIE workflow. Any contributions to the project should follow some basic tenets:
- **Interactive features should be seamless.** 
    - Never assume that the user of PIE++ is technologically adept. 
    - Simple is better than complex
    - Keep the user experience in mind--not everyone is a developer or power-user.
- **On-page (injected) implementations are better.**
    - For example, inventory reports are downloaded with a button injected directly onto the page, not through the extension's popup window.
- **Avoid dependencies whenever possible**
    - Less dependencies mean higher mobility and lower complexity.
    - When using external resources, ***always*** pay attention to the licensing! What needs attribution and what doesn't?
- **Maximize cross-platform compatibility.**
    - Always prefer the promise-based `browser-polyfill` APIs over browser-specific ones (i.e. use `browser.<FEATURE>` instead of `chrome.<FEATURE>`.
    - Adhere to Manifest V3 specs.
