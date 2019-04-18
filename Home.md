import requests, urllib3
import json
from urllib3.exceptions import InsecureRequestWarning
from urllib.parse import urlencode


urllib3.disable_warnings(InsecureRequestWarning)
endpoint = "https://http-intake.logs.datadoghq.com/v1/input/abfc40f7c6ab5915002a41f00acb534e?ddtags=env:prod,,user:my-user"


def build_url(api, **kwargs):
    url = "{ep}{api}?".format(ep=endpoint, api=api)
    url += urlencode(kwargs)
    return url

def execute_api_call(apiMethod='', method, auth=None, body=None,
        verify=False, callback=None, **kwargs):
    method = method.upper()
    url = build_url(apiMethod, **kwargs)
    proxies = {
               'http': '',
               'https': '',
              }
    try:
        response = requests.request( method, url,
                data=json.dumps(body),
                auth=auth,
                headers={"Content-Type": "application/json;charset=utf8"},
                verify=verify, timeout=5, proxies=proxies)
    except requests.exceptions.RequestException as e:
        logger.error("Error in API %s : %s" % (url, str(e)))
        raise ("Api Error")
    else:
        rTime = int(response.elapsed.microseconds / 1000)
        return process_response(response, callback)
		

def process_response(response, callback=None):
    data = json.loads(response.text)
    if response.status_code in range(200, 300):
        if callback:
            return callback(data)
        else:
            return data
    else:
        if response.status_code == 400:
            logger.error("Bad request %s: %s" % (response.status_code,
                str(data)))
            raise Exception("Bad request %s: %s" % (response.status_code,
                str(data)))
        if response.status_code == 401:
            raise Exception("Authentication error %s: %s" % (response.status_code,
                str(data)))
				
				
if __name__ == "__main__": # pragma: no cover

	params = {
        "apiMethod": "submitPath",
        "method": "POST",
        "body": None,
        "auth": None,
   
        }
	result = execute_api_call(**params)
	print(result)