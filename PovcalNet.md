The World Bank released software to reliably calculate poverty measures from grouped data, called [Povcal](http://web.worldbank.org/WBSITE/EXTERNAL/EXTDEC/EXTRESEARCH/EXTPROGRAMS/EXTPOVRES/EXTPOVCALNET/0,,contentMDK:21869518~menuPK:5315130~pagePK:64168445~piPK:64168309~theSitePK:5280443,00.html).  The desktop tool was moved to a web interface called PovcalNet to make the information more accessible to a broader audience.  This was a win.  The PovcalNet estimates of income distributions across low-income countries are best-in-class, and should be *eminently accessible to anyone*.  Still, as argued in [this post](http://www.cgdev.org/blog/global-poverty-data-should-be-public-data-set-and-three-requests) from the Center for Global Development, the PovcalNet web interface does not suffice as an open and accessible portal. The CGD authors urge PovcalNet to:

> **Embrace open data standards**. The PovcalNet website is great for many users. But for researchers who would like to seriously kick the tires behind the Bank’s calculations, it locks the data in an unnecessary straightjacket. Give us freely accessible, machine-readable files.

**The objective of this endpoint is to convert PovcalNet into a REST API**, readable from just about any machine or client-side program.  This project has wrapped up the esoteric and terminal PovcalNet service into a simple interface that corresponds to modern web design.  We have removed some of the complexity, noting that we have concurrently removed some of the rich features of PovcalNet.  The objective is to get web developers the most reliable information in the simplest way possible about global poverty.  As this project progresses, we can add in more options for power users, keeping the sensible defaults for casual users.

### Documentation

| parameter | type   | example | notes             |
|-----------|--------|---------|-------------------|
| country   | string | AUS     | ISO3 country code |
|           |        |         |                   |
|           |        |         |                   |
