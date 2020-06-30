import sys
import requests
from bs4 import BeautifulSoup

class Scraper:
    def gethtml(self, url):
        read_date = requests.get(url)
        html = read_date.text
        soup = BeautifulSoup(html, 'html.parser')

        return soup;

class scraping():

    #crawling, date_number
    def getInformation(self, crawling, data_name):
        self.crawling = crawling
        numbering = 0 

        max_number = len(data_name) 
        
        # 게시판정보 가져오기
        borad_data = self.crawling.find('table',{'class':'bbs_list_style'})
        
        for info in borad_data.find_all('b'):
            print (data_name[numbering], info.get_text())

            numbering += 1
            
            if numbering == max_number: 
                numbering = 0


if __name__ == '__main__':
    # url = 'http://www.petronet.co.kr/v3/index.jsp'

    url = 'http://www.shipowners.or.kr/statistics/shipping_index.php?ptype=&page=1&code=index_trend'
    scraper = Scraper()
    # scraper.gethtml(url)

    # Oil = getOilPrice()
    # Oil.koreaOil(scraper.gethtml(url))
    data_name = ['date', 'BDI', 'HRCI', 'WS', '380CST', 'SCFI(USWC)', 'SCFI(Europe)']
    test = scraping()
    test.getInformation(scraper.gethtml(url), data_name)
    