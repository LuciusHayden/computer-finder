# Laptop Price Predictor
 
Scrapes current laptop listings from Best Buy and predicts what each one should cost based on its specs.
 
## How it works
 
1. **Training.** A model is trained on a dataset of about 1,300 laptops (`laptop_price.csv`) with their specs and prices. Numeric features go through a power transform, text features are one-hot encoded, and the model is a Bayesian ridge regression. The trained model is saved to `model.joblib`, so training only happens once.
2. **Scraping.** The program loads Best Buy's laptop listings, opens each product page, and pulls the specs: brand, screen size, resolution, processor, memory, storage, graphics, operating system, and weight.
3. **Cleaning.** Scraped specs are converted to match the training data. For example, a full processor name is reduced to its family, such as "Intel Core i7".
4. **Predicting.** The model predicts a price for each laptop, and the program prints it next to the product link.
 
## Built with
 
Python, pandas, scikit-learn, BeautifulSoup, requests
 
## Running it
 
You need Python 3.10 or newer.
 
```sh
pip install pandas scikit-learn joblib beautifulsoup4 requests
python main.py
```
 
The first run trains the model and prints its error scores before it starts scraping.
 
## Limitations
 
- The training data is several years old, so predictions for current laptops are rough. Newer parts that aren't in the dataset are mapped to the closest older equivalent.
- The scraper depends on how Best Buy's pages are laid out, so it will break when the site changes.
- Not every bestbuy entry is standardized, this system would probably work better with a different computer seller who has more consistent data
  
The scraping and cleaning were most of the work. With a newer dataset, the same pipeline should give much better predictions.
 
