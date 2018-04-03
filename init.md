from .tableelementextender import TableElementKeywordsExtender as _TableElementKeywordsExtender
from .elementextender import ElementKeywordsExtender as _ElementKeywordsExtender
from .formelementextender import FormElementKeywordsExtender as _FormElementKeywordsExtender
import SeleniumLibrary as _seleniumlibrary
import sys

__all__=['TableElementKeywords','ElementKeywords','FormElementKeywords']

for name in __all__:
    module=locals()["_"+name+"Extender"]
    setattr(sys.modules["SeleniumLibrary.keywords"],name,module)
    sys.modules["SeleniumLibrary.keywords."+name]=module
    
sys.modules.pop("SeleniumLibrary")
import SeleniumLibrary

class WalmartExtendedSeleniumLibrary():
    ROBOT_LIBRARY_SCOPE = 'GLOBAL'
    def Show_Updated(self):
        return "SeleniumLibrary Keywords Extended"
