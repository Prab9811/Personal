RMD := CS3.Rmd
HTML := CS3.html

.PHONY: all clean force

all: $(HTML)

# Rebuild only when the source Rmd is newer than the generated HTML.
$(HTML): $(RMD)
	Rscript -e 'rmarkdown::render("$(RMD)", output_format = "html_document")'

# Force a rebuild even if timestamps indicate the target is up to date.
force:
	$(MAKE) -B $(HTML)

clean:
	rm -f $(HTML)
