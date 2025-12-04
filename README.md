import pytest
import requests

from selenium import webdriver
from selenium.webdriver.chrome.service import Service
from selenium.webdriver.chrome.options import Options

TOKEN = 'API_TOKEN'
URL = 'https://api.pokemonbattle-stage.ru'


@pytest.fixture(scope="function")
def browser():
    """
    Basic fixture
    """
    chrome_options = Options()
    chrome_options.add_argument("start-maximized") # открываем на полный экран
    chrome_options.add_argument("--disable-infobars") # отключаем инфо сообщения
    chrome_options.add_argument("--disable-extensions") # отключаем расширения
    chrome_options.add_argument("--disable-search-engine-choice-screen") # отключаем выбор движка для поиска
    # chrome_options.add_argument("--headless") # спец. режим "без браузера"
    
    service = Service()
    driver = webdriver.Chrome(service=service, options=chrome_options)
    yield driver
   # driver.quit()

@pytest.fixture(scope="function")
def knockout():
    """
    Knockout fixture
    """
    HEADER = {'Content-Type': 'application/json', 'trainer_token': TOKEN}
    pokemons = requests.get(url='https://api.pokemonbattle-stage.ru/v2/pokemons', params={"trainer_id":3285})
    for pokemon in pokemons.json()['data']:
        if pokemon['status'] !=0:
            requests.post(url='https://api.pokemonbattle-stage.ru/v2/pokemons/knockout',
                          headers=HEADER, json={"pokemon_id":str(pokemon['id'])})  
import pytest
import requests
import random

from loguru import logger
from selenium import webdriver
from selenium.webdriver.chrome.service import Service
from selenium.webdriver.chrome.options import Options
from selenium.webdriver.common.by import By
from selenium.webdriver.support.wait import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC

URL = 'https://pokemonbattle-stage.ru/'
LOGIN = 'valid_login'
PASS = 'valid_pass'
TOKEN = 'API_TOKEN'
HEADER = {'Content-Type': 'application/json', 'trainer_token': TOKEN}

def test_positive_log(browser):
    """
    TRP-1 Open browser
    """
    browser.get(URL)

    email_input = browser.find_element(by=By.CSS_SELECTOR, value='[class="MuiInputBase-input MuiOutlinedInput-input k_form_f_email css-1pk1fka"]')
    email_input.click()
    email_input.send_keys(LOGIN)
    
    password_input = browser.find_element(by=By.CSS_SELECTOR, value='[class="MuiInputBase-input MuiOutlinedInput-input MuiInputBase-inputAdornedEnd k_form_f_pass css-qwdxx6"]')
    password_input.click()
    password_input.send_keys(PASS)
    
    button_enter = browser.find_element(by=By.CSS_SELECTOR, value='[class="MuiButtonBase-root MuiButton-root MuiButton-contained MuiButton-containedPrimary MuiButton-sizeLarge MuiButton-containedSizeLarge MuiButton-colorPrimary MuiButton-fullWidth MuiButton-root MuiButton-contained MuiButton-containedPrimary MuiButton-sizeLarge MuiButton-containedSizeLarge MuiButton-colorPrimary MuiButton-fullWidth style_1_popup_white_base_button_orange style_1_caption_14_500 k_form_send_auth css-cm2fpt"]')
    button_enter.click()

    WebDriverWait(browser, timeout=10, poll_frequency=2).until(EC.url_to_be(URL))

    trainer_id = WebDriverWait(browser, timeout=10, poll_frequency=2).until(
        EC.presence_of_element_located((By.CSS_SELECTOR, '[class="header_card_trainer_id_num"]')))
    text_id = trainer_id.text
    assert text_id == '3285', 'Unexpected trainer id'

CASES = [
    ('1','your777yandex.ru', PASS, 'Введите корректную почту'),
    ('2', LOGIN, 'Povodol232Krek', 'Неверные логин или пароль'), #bug на стейдже, кнопка "войти" не срабатывает
    ('3','your777@yandex', PASS, 'Введите корректную почту'),
    ('4','',PASS, 'Введите почту'),
    ('5',LOGIN,'','Введите пароль'), # меняется ID 'standard-weight-helper-text' т.е. селектор надо править
    ('6','your777@yandexru','','Введите корректную почту') # есть 2 надписи ошибок, с разными локаторами по CSS и ID class* даёт в text только 1 надпись 
]

@pytest.mark.parametrize('case_number, email,password,alerts', CASES)
def test_negative_log(case_number, email, password, alerts, browser):

    """
    TRP-1 Negative cases
    """
    logger.info(f'CASE {case_number}')
    browser.get(URL)

    email_input = browser.find_element(by=By.CSS_SELECTOR, value='[class="MuiInputBase-input MuiOutlinedInput-input k_form_f_email css-1pk1fka"]')
    email_input.click()
    email_input.send_keys(email)
    
    password_input = browser.find_element(by=By.CSS_SELECTOR, value='[class="MuiInputBase-input MuiOutlinedInput-input MuiInputBase-inputAdornedEnd k_form_f_pass css-qwdxx6"]')
    password_input.click()
    password_input.send_keys(password) ### лишь интернет был хороший

    button_enter = browser.find_element(by=By.CSS_SELECTOR, value='[class="MuiButtonBase-root MuiButton-root MuiButton-contained MuiButton-containedPrimary MuiButton-sizeLarge MuiButton-containedSizeLarge MuiButton-colorPrimary MuiButton-fullWidth MuiButton-root MuiButton-contained MuiButton-containedPrimary MuiButton-sizeLarge MuiButton-containedSizeLarge MuiButton-colorPrimary MuiButton-fullWidth style_1_popup_white_base_button_orange style_1_caption_14_500 k_form_send_auth css-cm2fpt"]')
    button_enter.click()

    WebDriverWait(browser, 5).until(
            EC.any_of(
                EC.presence_of_element_located((By.ID, 'k_email-helper-text')),
                EC.presence_of_element_located((By.CSS_SELECTOR, '[class*="auth__error"]'))
            )
        )

    allerts_messages = None
    try:
        allerts_messages = browser.find_element(by=By.ID, value='k_email-helper-text') # Поиск элементов по ID
    except:
        allerts_messages = browser.find_element(by=By.CSS_SELECTOR, value = '[class*="auth__error"][class*="k_main_error_text"]')
            
            
    if allerts_messages:
        print("Есть контакт:", allerts_messages.text)
    else:
        print("Нет элемента.")
            
    allerts_list = allerts_messages.text
    assert allerts_list == alerts,'Unexpected alerts in authentication form'
    assert True, ''

def test_e2e_api(browser, knockout):
    """
    TRP-3 E2E test
    """
    browser.get(URL)

    email_input = browser.find_element(by=By.CSS_SELECTOR, value='[class="MuiInputBase-input MuiOutlinedInput-input k_form_f_email css-1pk1fka"]')
    email_input.click()
    email_input.send_keys(LOGIN)
    
    password_input = browser.find_element(by=By.CSS_SELECTOR, value='[class="MuiInputBase-input MuiOutlinedInput-input MuiInputBase-inputAdornedEnd k_form_f_pass css-qwdxx6"]')
    password_input.click()
    password_input.send_keys(PASS)
    
    button_enter = browser.find_element(by=By.CSS_SELECTOR, value='[class="MuiButtonBase-root MuiButton-root MuiButton-contained MuiButton-containedPrimary MuiButton-sizeLarge MuiButton-containedSizeLarge MuiButton-colorPrimary MuiButton-fullWidth MuiButton-root MuiButton-contained MuiButton-containedPrimary MuiButton-sizeLarge MuiButton-containedSizeLarge MuiButton-colorPrimary MuiButton-fullWidth style_1_popup_white_base_button_orange style_1_caption_14_500 k_form_send_auth css-cm2fpt"]')
    button_enter.click()

    WebDriverWait(browser, timeout=10, poll_frequency=2).until(EC.url_to_be(URL))

    element = WebDriverWait(browser, 10).until(
    EC.element_to_be_clickable((By.CSS_SELECTOR, '[class="header_card_trainer_id_num"]')))
    element.click()

    WebDriverWait(browser, 10).until(
    lambda browser: int(browser.find_element(By.CSS_SELECTOR, '[class="total-count history-info_count"]').text) > 0)
    
    pokemon_count_before = browser.find_element(by=By.CSS_SELECTOR, value='[class="total-count history-info_count"]')
    count_before = int(pokemon_count_before.text)

    body_create = {
        "name": "generate",
        "photo_id": random.randint(1, 1000)
    }
    response_create = requests.post(url='https://api.pokemonbattle-stage.ru/v2/pokemons', headers=HEADER, json=body_create)
    assert response_create.status_code == 201, 'Unexpected status code'
    browser.refresh()

    WebDriverWait(browser, 5).until(
            EC.any_of(
                EC.presence_of_element_located((By.CSS_SELECTOR, '[class="total-count history-info_count"]'))
            )
        )
    
    pokemon_count_after = browser.find_element(by=By.CSS_SELECTOR, value='[class="total-count history-info_count"]')
    count_after = int(pokemon_count_after.text)

    assert count_after - count_before ==1, ''
                          
