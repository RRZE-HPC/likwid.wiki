TARGET	=	likwidquickreference

L	=	latex
M	=	makeindex
B	=	bibtex
P	=	dvipdf
F	=	inkscape
X	=	gracebat
D	=	dvips
DPDF	=	dvipdf

.PHONY: pdf clean distclean

SOURCES	= $(wildcard *.tex)

EPSE	= $(patsubst figures/agr/%.agr,figures/%.png,$(wildcard figures/agr/*.agr)) $(patsubst figures/svg/%.svg,figures/%.png,$(wildcard figures/svg/*.svg))

$(TARGET).pdf: $(SOURCES) $(EPSE)
	pdflatex $(TARGET).tex && pdflatex $(TARGET).tex 
	#pdflatex $(TARGET).tex && bibtex $(TARGET) && pdflatex $(TARGET).tex && pdflatex $(TARGET).tex 

pdf:	$(TARGET).pdf

ps: $(TARGET).ps $(TARGET).dvi

figures/%.png: figures/svg/%.svg
	$(F) -z -f $< -E $@

figures/%.png: figures/agr/%.agr
	$(X) -hdevice PNG -hardcopy $< -printfile $@

%.ps: %.dvi
	$(D) -t letter -Ppdf -o $@ $<

%.pdf: %.ps
	ps2pdf14 -dPDFSETTINGS=/prepress -dEmbedAllFonts=true $<

clean:
	-rm -f *.aux *.dvi *.log *.bbl  $(TARGET).pdf

distclean: clean
	-rm -f *~ *.blg *.idx *.ind *.ilg *.toc $(EPSE) $(TARGET).pdf


