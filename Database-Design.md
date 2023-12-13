# Entities:
- User: the user using application
- ScraperRequest: user upload a csv to create a ScraperRequest 
- ScraperResult: in a ScraperRequest have many keywords and each keyword we generate a result for it
- ScraperRequestResult: connect of ScraperRequest andScraperResult because: ScraperRequest have many ScraperResult and ScraperResult can belongs to many ScraperRequest (for cache ScraperResult)

# Database:




