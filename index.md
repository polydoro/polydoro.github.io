---
layout: default
---

## Position & Education

Macroeconomist at Absolute Investments.  
PhD in Economics, University of Rochester.

- GitHub: https://github.com/polydoro  
- LinkedIn: https://www.linkedin.com/in/polydoro

## AI Research

{% assign papers = site.pages | where: "layout", "research" | sort: "publication_order" | reverse %}
{% for paper in papers %}
  {% include research-card.html paper=paper %}
{% endfor %}

## Interests

- Artificial intelligence and economic research
- Incomplete-information HANK models  
- Non-Bayesian beliefs  
- Formal methods (Lean / theorem proving)

🌿 *Leaves may be sorry. Branches must be certain.*  
*Promotion eliminates apology.*  
*Certification tolerates none.*
