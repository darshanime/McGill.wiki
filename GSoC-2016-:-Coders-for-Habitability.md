##Basic Information :

**Name** : Darshan Chaudhary

**e-mail** : deathbullet@gmail.com

**Github** : darshanime

**Blog** : [darshanime.github.io](https://darshanime.github.io)

##Background and Programming Skills

I am a final year student pursuing B.E. (Hons.) Mechanical Engineering from  Birla Institute of Technology and Science - Pilani, Hyderabad. I have admired the universality of Maths since my school days and have grown to like the beauty and power it possesses. After studying Math rigorously in school, I took several courses in college including Calculus, Prob & Stat, Linear Algebra and Ordinary Differential Equations.

I had used Java for 2 years in high school before shifting to Python in college. The thing I love the most about Python is the ease with which I can convert my ideas to code. I am familiar with Git/Github and work on Ubuntu 14.04.

##Project proposal

I would like to work on **Coders for Habitability**. The idea is to build a data reduction pipeline for space-based infrared observations. The raw images captured by the Infrared Array Camera of the exoplanets eclipse/transits are to be processed and resolved to ultra-high precision time-resolved photometry so that the we can study the light curves and characterize the atmospheres of the transiting extrasolar planets. The high accuracy is mandatory for studying the atmospheres of the exoplanets. 

This is a very exciting project to me because I will get to learn about and implement the latest data reduction techniques(with some papers as recent as Feb 2016). In the process of perusing the ideas, I hope to come up with some of my own and contribute to the research efforts.

I believe I am competent and able to complete this project because:

* **Prior experience**

    I worked on an age-gender detection pipeline where, like in this project, I had to process thousands of images. The processing required for the images was similar to what I shall be doing for this project; namely background subtraction, selectively removing bad frames and there, ultimately passing them through a convolution neural network.

* **Math knowledge**

    I have taken several machine learning courses in the past and am familiar with the math used in the data reduction techniques. Specifically, I am familiar with calculus, linear algebra, probability distributions, linear models for regression and classification, Neural networks, SVMs, Bayesian ML.

* **Open source contributions**

    I have contributed to SymPy, a computer algebra system and part of the SciPy stack. I also have worked on Scrapy, a web scraping framework apart from a few personal software development projects.

By the end of this summer, I hope to get well versed with the latest data decorrelation techniques and hope to come up with some novelties of my own in the field. I hope too to get good experience writing scientific software following the best design principles. Completing this project will get me the confidence to handle large datasets, convert latest research into code and write robust software. These skills will enable me to conduct further independent research on the topic. 

After my undergraduation, I would like to pursue postgraduation in data science. This project will be the best step forward in that direction. The experience, both in terms of Maths and software development will be invaluable in my research efforts. I have a solid Math background and this project will expose me to a suite of data analysis techniques, from which I can learn and come up with some novelties of my own. 

That being said, I will have to prepare myself for the challenges that will inevitably come in the way. I will have to learn more about the astronomy details and will consult my mentor for the same. The main challenge of this project will be the precision required to get reliable results and the large datasets. I look forward to discuss methods to solve these problems with my mentor. 

I can consider myself as an outsider to the study of exoplanets and their light curves. However, I can offer fresh perspectives because in the end, the problem is really a mathematical one. In my projects and coursework, I have been exposed to different kinds of problems, I can use that experience here to look at the problem in a new way, learning some Astronomy along the way. 

I have no other commitments during the summer and shall sincerely dedicate the entire time to the project. 

**It would be the experience of a lifetime to travel to Montreal and work with McGill Space Institute in person. However, if that is not possible, I can work remotely as well.**

##Implementation

The main objective of the project is to write a data reduction pipeline. I considered the observations made by the IRAC, the most widely instrument on the *Spitzer* for observing exoplanets, specifically the data provided for the IRAC data challenge 2015. The main instrumental effect affecting Spitzer /IRAC data at 4.5 μm is due to the pointing variations and intra-pixel gain variations and spacecraft-induced motion, so called pixel-phase effect.

The measured flux from the star is correlated with its position on the detector, hence initially, researchers tried correcting the data with a polynomial function of the stellar centroid. Another method that was tried was to use a simple radial function from a pixel’s center. 

It soon became clear, however, that a single polynomial surface does not sufficiently describe the intra-pixel gain variations. Multiple reanalysis of the same datasets with the polynomial method show that, in some cases, results can be sensitive to some specific options/variants, such as the degree of the polynomial adopted, partial data rejection, including temporal or other decorrelations.

Hence, over the past decade, a suite of techniques for removing time-correlated noise in IRAC data have been developed. I would be working to implement these latest techniques in the project to reliably decorrelate the data.

I did a study of the popular methods to do the same and came across these techniques which we can implement. 
This [reference paper](http://arxiv.org/pdf/1601.05101v2.pdf) has been very helpful in providing a nice summary of all the various methods.

1. **kNN regression**

    Reference paper : [Lewis et al.](http://iopscience.iop.org/article/10.1088/0004-637X/766/2/95/meta;jsessionid=82C8E74FCF1DFFFCCF350301F693A15F.c3.iopscience.cld.iop.org)

    This is one of the earlies nonparametric approaches used to measure and remove the systematics in the data. k-nearest neighbor kernel regression is used to map the intra-pixel gain as a function of centroid position, using a weighted sum of the measured fluxes instead of a predetermined function of centroid.

2. **BiLinearly Interpolated Subpixel Sensitivity (BLISS)**

    Reference paper : [Stevenson et al](http://arxiv.org/pdf/1108.2057.pdf)

    It is a new technique to model two position-dependent systematics (intra-pixel variability and pixelation) by mapping the pixel surface at high resolution.
BLISS mapping uses bilinear interpolation over a photometric dataset, to predict the intra-pixel response at a given (x, y) location. The procedure establishes a sub-pixel rectangular grid of node points, referred to as “knots,” spanning the dataset. Each knot is assigned the mean flux value from among all points in the dataset for which that knot point is the nearest. The intra-pixel gain at a given data point is then computed from the knot fluxes via bilinear interpolation to the point (x, y).

3. **Independent Component Analysis**

    Reference paper : [Morello et al](http://arxiv.org/pdf/1601.03959v3.pdf)

    ICA is a non-parametric technique for separating blended signals, with little specific a priori knowledge of their structure. In contrast to principle component analysis, ICA does not assume that the statistically independent signals follow Gaussian distributions, and in fact attempts to maximize the non-Gaussianity after separation.

4. **Pixel Level Decorrelation**

    Reference papers : [Deming et al](http://arxiv.org/pdf/1411.7404v2.pdf), [Wong et al.](http://www.lpl.arizona.edu/~showman/publications/wong-etal-2015.pdf)

    The pixel level decorrelation technique is a parametric method that expresses the correlated
noise in terms of a Taylor expansion sum of individual pixel values, instead of a function of centroid position. The
Taylor expansion partial derivatives become linear coefficients multiplying the normalized pixel values, a function
that can be fit and removed.

5. **Gaussian Process models**

    Reference paper : [Evans et al](http://arxiv.org/pdf/1504.05942v1.pdf)

    Gaussian process regression is a procedure for using the correlation properties of a dataset to predict the value at an arbitrary point.

I am confident of being successfully being able to convert the literature into code with the mentorship of Prof. Nicolas Cowan.

##Demo Exercises

Along with the application for this project, the applicant was asked to write a basic data pipeline that takes in the FITS images and outputs a flux vs. time curve for the exoplanet. I have completed the exercise, it can be viewed [here]()

I also would like to strengthen my application by sharing that I fulfill the qualifications for the **Gravitational Waves, Pulsars and NANOGrav** project as well and hence can assist the student working on the project full time by discussing problems or helping review their code. I have completed the exercise for this project too, it can be seen [here](http://darshanime.github.io/McGill). 

As asked, I have created dynamic plot visualization with:
- different colors for the data points depending on the value of the `Binary` variable 
- mouse hovering reveals data for each data point
- plot zooming in and out with dynamic axis labeling

##Timeline

###**Community bonding period (April 23 - May 23)**

Goal : 

* This will be crucial time for me, to revise my Math concepts and learn new techniques, methods that I would need to complete this project. I would also, in consultation with my mentor, prepare a blueprint for the implementation of the different techniques. I plan to have all the big details in place for the methods so that I can start coding effectively when the coding period starts.

### **Week 1, 2**

**Goal**

I will implement the base pipeline in the first two weeks. This involves writing the API for 

1. Opening and reading FITS files
2. Dealing with `nan` values
3. Finding the centroid of the sources
4. Background subtraction using `mean`, `median` subtraction

This preprocessing will be common for all the various methods

### **Week 3, 4**

**Goal**

Implement the **kNN regression** method using the reference paper mentioned. It would take in the preprocessed data and output a light curve for the exoplanet. 
Write documentation and tests. 

### **Week 5, 6**

**Goal**

Implement the **BLISS method** using the reference paper mentioned. 
Write documentation and tests.

______
### **Midterm Evaluation**
______

### **Week 7, 8**

**Goal**

Work on the **ICA method** for analyzing the data. 
Documentation and tests.

### **Week 9, 10**

**Goal**

Finish **Pixel Level Decorrelation** method. Tests and documentation.


### **Week 11, 12**

**Goal**

Complete **Gaussian Process models** along with tests and documentation. 

### **Week 13**

**Goal**

Implement any new novel method that I come up with. After having spent the entire summer with the different techniques, I could surely think about new ways of looking at the problem. 


Buffer period. Resolve any backlogs if present. 