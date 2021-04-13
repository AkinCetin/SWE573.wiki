## **Software Requirements Elicitation**


### **Functional Requirements**

1.1. As a user, I want to search a document using search bar.

1.2. As a user, I want to be able to filter my search by Author, Title, Publish Date.

1.3. As a user, I want to be able to create semantic tags.

1.4. As a user, I want to be able to filter my search using domain specific concepts such as anatomy, disease, patients.

1.5. The system shall use PubMed for articles.

1.6. As a user, I want to search using multiple words.

1.7. As a user, I want to be able to search a scientific document with queries

1.8. The system shall support The Entrez utilities for retrieving article information.

1.9. The system shall support the W3C Activity Stream to inform users of new activity.

1.10. As a user, I want to see related research documents for my searches.

1.11. The system shall use PubMed database for the articles.

1.12. The system shall include 40k to 60k articles.

1.13. The system shall be accessible only to the registered users.

1.14. The users, shall submit an application in order to register to the system.

1.15. The system admins shall review the submitted applications verify the applicants.




### **Questions**

1. Search func to search for documents but we added some new func. why do we need to add new features?
If I have a query which is very specific to concept, it is not very useful. We are interested in left amygdala f.i. rather that amygdala itself. 

2.
extracting sci doc is important

at least 40k doc should be there 

from pudmed, the keywords can be taken from there. It will comes with the API.

pubmedden çektiklerimizin Wikidata uri ı olur ve bunlar aynı url'a bağlıysa onları classify edebiliriz. bank örneği gibi bankanı uri i ile oturağın uri i farklı wikidatada. 

left amygdala is a subclass of something and if I can use it on Wikidata I can understand what is in the document and what it really is. basically you know left amygdala is amygdala so that I can also search amygdala as well.

I want to search something that 

sing up şeklinde olacak fakat sign up süreci kontrol edilecek ki herkes tagleyemesin. kötü tagleme kısmında admin alert edilerek aksiyon alınabilir.

user diyecek ki bu makale wikidatadaki bu uri ile eşleşiyor. ve bu şekilde tagleyecek.

this is a research community. I might want to follow someone and you want to see that person's activity such as person a did this to this article etc.

this is not a keyword query it is a semantic query

create mockups with realistic data next week


glossary eklenmeli




