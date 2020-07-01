# Python

## ICP-7

## Machine Learning

### NLP features like unigram, bigram, trigram, tokenization, pos tagging, lemmatization, normalization, entity extraction.

### Objective

To explore all the NLP features

## Tasks



1.a.Create of SVC model and calculating the accuracy score

1.b.Changing the tfidfvectorizer to bigram and setting the ngram range to (1,2) and calculating the score

1.c.Setargument stop_words='english'and calculating the score

2.Extracting the data from encylopedia url 

3.Saving The data extracted above to a new file input.txt.

4.Applying NLP features on input.txt createdin question3



### Softwares Required:

1.Python 3 or Python 2 or Anaconda

2.Pandas

3.scikit-learn libraries.

4.NLTK


### Tasks performed:

### QUESTION -1

**1.a.Create of SVC model and calculating the accuracy score.**

* Identifying all the categories in the "fetch_20newsgroups" dataset.

from pprint import pprint

twenty_train1 = fetch_20newsgroups(subset='train', categories=None, shuffle=True)

pprint(list(twenty_train1.target_names))

![](https://github.com/RoshiniVarada/Python/blob/master/ICP7/outputs/1.PNG)

*The subset of categories that are into consideration are (Since taking all categories takes a lot of time to calculate.Inorder to consider all categories set categories to "None".

![](https://github.com/RoshiniVarada/Python/blob/master/ICP7/outputs/2.PNG)

*Now the accuracy score is calculated 

![](https://github.com/RoshiniVarada/Python/blob/master/ICP7/outputs/3.PNG)


**1.b.Changing the tfidfvectorizer to bigram and setting the ngram range to (1,2) and calculating the score**

*The vector is transformed into a bigram by setting ngram_range=(1,2) and the accuracy score is calculated.

tfidf_Vect = TfidfVectorizer(ngram_range=(1,2))

X_train_tfidf = tfidf_Vect.fit_transform(twenty_train.data)

clf = SVC()

*Now the accuracy score is of Bigram

![](https://github.com/RoshiniVarada/Python/blob/master/ICP7/outputs/4.PNG)


**1.c.Setargument stop_words='english'and calculating the score**

*Now the accuracy score is calculated after setting the argument as "stop_words='english'"

tfidf_Vect = TfidfVectorizer(stop_words='english')

X_train_tfidf = tfidf_Vect.fit_transform(twenty_train.data)

clf = SVC()

*Now the accuracy score is 

![](https://github.com/RoshiniVarada/Python/blob/master/ICP7/outputs/5.PNG)

### QUESTION -2

**2.Extracting the data from encylopedia url**

The data can be extracted from  the "https://en.wikipedia.org/wiki/Google" using beatutifulsoup imported from bs4.

url = "https://en.wikipedia.org/wiki/Google"

resp = requests.get(url)

soup = BeautifulSoup(resp.text, 'html.parser')

data = soup.find('div', {'class': 'mw-parser-output'})

![](https://github.com/RoshiniVarada/Python/blob/master/ICP7/outputs/16.PNG)

### QUESTION -3

**3.Saving The data extracted above to a new file input.txt.**

with open('input.txt', 'w', encoding='utf-8') as f:

    f.write(str(data.text))


And the output is 

![](https://github.com/RoshiniVarada/Python/blob/master/ICP7/outputs/6.PNG)


### QUESTION -4

**4.Applying NLP features on input.txt createdin question3**

**a. Tokenization**

Word Tokens:

word_tokens =word_tokenize(text)

![](https://github.com/RoshiniVarada/Python/blob/master/ICP7/outputs/7.PNG)

Sentence Tokens:

sent_tokens = sent_tokenize(text)

![](https://github.com/RoshiniVarada/Python/blob/master/ICP7/outputs/8.PNG)

**b. POS**

n_pos = nltk.pos_tag(word_tokens)

![](https://github.com/RoshiniVarada/Python/blob/master/ICP7/outputs/12.PNG)

**c.Stemming**

PORTER STEMMING

from nltk.stem import PorterStemmer

ps = PorterStemmer()

stemmed_output = ' '.join([ps.stem(w) for w in word_tokens])

![](https://github.com/RoshiniVarada/Python/blob/master/ICP7/outputs/11.PNG)


Lancaster STEMMING

from nltk.stem import LancasterStemmer

ls=LancasterStemmer()

lsstemmed_output = ' '.join([ls.stem(w) for w in word_tokens])


![](https://github.com/RoshiniVarada/Python/blob/master/ICP7/outputs/13.PNG)



Snowball STEMMING

from nltk.stem import SnowballStemmer

ws=SnowballStemmer("english")

wsstemmed_output = ' '.join([ws.stem(w) for w in word_tokens])

![](https://github.com/RoshiniVarada/Python/blob/master/ICP7/outputs/14.PNG)


**d.Lemmatization**


lemmatized_output = ' '.join([lemmatizer.lemmatize(w) for w in word_tokens])


![](https://github.com/RoshiniVarada/Python/blob/master/ICP7/outputs/10.PNG)



**e.Trigram**


trigrams = ngrams(word_tokens,3)


![](https://github.com/RoshiniVarada/Python/blob/master/ICP7/outputs/9.PNG)


**f.Named Entity Recognition**


noe = ne_chunk(n_pos)


![](https://github.com/RoshiniVarada/Python/blob/master/ICP7/outputs/15.PNG)



