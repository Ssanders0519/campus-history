---
# Change these five lines as soon as you copy this starter.
title: James Fulton Zimmerman
author: Serenity Sanders
category: Administration                  # change to a category from the student guide
header-image: sample-archive-photo.jpg   # the filename of your own image
header-caption: Replace with where your header image came from. Plain text only, no links.

# Fill these in later, once your research is under way.
card-description:James Fulton Zimmerman is one of the most influential presidents UNM has seen. He worked incredibly hard to improve our University.
start:                                   # 1944

# Leave this line as it is.
layout: essay
--

## James Fulton Zimmerman and His Impact on the University of New Mexico

James Fulton Zimmerman was one of the most influential presidents in the history of the University of New Mexico (UNM). Serving as the university's seventh president from 1927 until 1944, Zimmerman helped transform UNM from a relatively small educational institution into a growing university with stronger academic programs, research opportunities, and a distinctive campus appearance. His leadership took place during the Great Depression and the beginning of World War II, making his accomplishments especially significant.

James Fulton Zimmerman was born on September 11, 1887, in Glen Allen, Missouri. Before coming to New Mexico, he attended Vanderbilt University, where he earned his undergraduate and master's degrees. He later attended Columbia University in New York, earning his Ph.D. in 1925. His academic background focused on history and political science. In 1925, Zimmerman moved to Albuquerque with his wife, Adella, after accepting a position as a professor of political science at the University of New Mexico. Only two years later, in 1927, he became the university's seventh president. His formal inauguration took place on June 4, 1928, with New Mexico Governor Richard C. Dillon and Stanford University President Ray Lyman Wilbur among those attending.

<!-- Full-width figure. This is the default for any landscape photo wider than about 700px.
     image-path is just the filename: upload your images into this essay's folder,
     next to index.md. -->

{% include images/figure.html
  class="img-center"
  width="100%"
  caption="Replace this caption. Say why the image matters, not just what it shows, then cite where you found it: [Center for Southwest Research](https://econtent.unm.edu/), collection and box number."
  image-path="sample-archive-photo.jpg"
%}

Every image needs a caption, including this one. A caption should explain what the reader should notice and where the image came from. Captions accept Markdown, so use `[source](https://example.com/)` to link to a digital collection whenever the image has an online home.

One of Zimmerman's biggest accomplishments was expanding the university's academic programs. In 1928, he established the College of Education, which eventually became today's
College of Education and Human Sciences. In 1935, he helped establish the General College, now known as University College. In 1936, he created the College of Fine Arts,
providing students with additional opportunities to study creative and artistic subjects. He also supported graduate education, scientific research, and stronger connections
with other countries, particularly those in Latin America. These efforts helped UNM become an important educational and research institution in the Southwest.

Zimmerman also played an important role in expanding the university's research opportunities. In 1927, he worked with archaeologist Edgar Lee Hewett to establish UNM's
Department of Anthropology. The department initially focused on Southwestern archaeology and ethnology, studying the history and cultures of the region. This was important
because New Mexico has a long history of Indigenous and Hispanic communities, and the department helped establish a stronger academic interest in those subjects. According to
historian D. Fowler's 2003 article, E. L. Hewett, J. F. Zimmerman, and the Beginnings of Anthropology at the University of New Mexico, 1927–1946, Zimmerman and Hewett were
both important figures in developing anthropology at UNM.

Another major part of Zimmerman's presidency was the physical expansion and architectural development of the campus. He wanted the university to have a consistent appearance
that reflected New Mexico's regional history and culture. He supported the Spanish-Pueblo Revival architectural style, which incorporated elements inspired by Pueblo and
Spanish Colonial buildings. Zimmerman encouraged Santa Fe architect John Gaw Meem to work with the university and help develop its architectural identity. Some of the most
recognizable buildings constructed during this period included Scholes Hall, Anthropology Hall, and Zimmerman Library. The library, completed in 1936, was especially
significant because it provided students and faculty with improved research and educational resources. The campus expansion was supported partly by federal New Deal funding
during the Great Depression.

Zimmerman also strengthened UNM's connections with Latin America. In 1939, he established Latin American Studies, recognizing the importance of New Mexico's geographic, cultural, and historical connections with Latin American countries. In 1941, the School of Inter-American Affairs was established under Professor Joaquín Ortega. These developments helped create a foundation for the university's continuing interest in Latin American research and education.

Unfortunately, Zimmerman's presidency ended with his death in 1944. By that time, enrollment at UNM had increased from approximately 610 students in 1925 to nearly 2,600 students. His death occurred during World War II, just before the major increase in college enrollment that followed the war and the passage of the G.I. Bill. His executive assistant, Thomas L. Popejoy, later became president in 1948 and continued the university's expansion.

<!-- Carousel: use when you have three or more images that belong together but do not
     each need their own paragraph. Images are split on commas, captions on the | character.
     Carousel captions are plain text: Markdown links will NOT work here, so write out
     the collection name and box number instead of linking. -->

{% assign images =
"sample-archive-photo.jpg,
sample-second-photo.jpg,
sample-primary-source.jpg" | split: ','
%}

{% assign headers =
"Replace with a short slide title,
Replace with a short slide title,
Replace with a short slide title" | split: ','
%}

{% assign captions =
"Replace this caption. Explain what this slide shows and why it matters. Center for Southwest Research, collection name, box number.|
Replace this caption. Every slide needs one. Center for Southwest Research, collection name, box number.|
Replace this caption. Plain text only in carousels, so spell out the source instead of linking. Center for Southwest Research, collection name, box number." | split: '|'
%}

{% include images/carousel.html
  images=images
  headers=headers
  captions=captions
%}

Delete the carousel if you do not have a set of images that works this way. Three related photographs, a series of floor plans, or a run of newspaper clippings are all good candidates. Two images that need to be compared directly are usually better as a pair than as a carousel.

## Overall

Overall, James Fulton Zimmerman left a lasting impact on the University of New Mexico. His contributions included expanding academic programs, encouraging research, developing anthropology and Latin American studies, and creating the architectural identity that makes the campus recognizable today. His leadership helped establish UNM as an important university in the Southwest. Even after his death, his influence continued through the programs, buildings, and educational opportunities he helped create.

<!-- Portrait documents are the exception to the full-width rule. A tall scan at 100%
     is over 1200px tall and swallows the screen, so center it and leave it near 55%.
     Keep it centered, not floated. -->

{% include images/figure.html
  class="img-center"
  width="55%"
  caption="Replace this caption. Tell readers what to notice in the document and why it changes how they should understand your topic. Cite the collection, box, and folder."
  image-path="sample-primary-source.jpg"
%}

{% capture bibliography %}
- Replace this with your first source. Include enough detail that someone else could find it: collection name, box, and folder for archival material.
- Replace this with your second source.
- Replace this with your third source.
{% endcapture %}

{% include typography/bibliography.html
  title="Bibliography"
  content=bibliography
%}
