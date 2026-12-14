# Hair Project Phase 0: Parting Line

A purely geometric hair model constructed using Python, that is conscious of a substantial range of human hair curvature, 
utilizing differential geometry, probability theory and linear algebra to generate a large variety of hair types
on a hemispherical plot. input two intervals, one for curvature and one for torsion, whos bounds are in [0,1]
into the plot_hair_strands function, and choose haircolour and skincolour from the SkinHairMaps. 

Ongoing Improvements:
1. Fixing breakdown of unit speed parameterization, and refining curve construction
2. Removing rotation redudancies, and general refinements 
3. I want to implement a Markov decision process, likely soft every visit Monte carlo control, that rewards the distance between hair strands at a given point,
likely dependent on a number of other factors, with positions as states and adjustments to the Darboux vector as actions

**Author:** Amare McDonald  
**Year:** 2026  
**License:** [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/)

1st pdf: 📄 [Read the PDF](./HairProject_PaperF.pdf)

---

© 2026 Amare McDonald 
This work is licensed under CC BY-NC-ND 4.0.  
You're welcome to share this PDF with other professionals, partners and students; just keep it unchanged and credit me.

**Contact:**  
- Email: amaremcdonald9@gmail.com  
- LinkedIn: https://www.linkedin.com/in/amare-mcdonald-b73982263/ 
- GitHub: https://github.com/Amr939e/Hair-Project-Phase-0
