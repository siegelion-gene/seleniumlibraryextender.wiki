from SeleniumLibrary.keywords.element import ElementKeywords as _elementkeywords
from SeleniumLibrary.base import keyword

class ElementKeywordsExtender(_elementkeywords):
    @keyword
    def is_element_visible(self, locator):
        element = self.element_finder.find(locator, required=False)
        if element is not None:
            return element.is_displayed()
        return None

    
    @keyword    
    def is_element_present(self, locator):
        element = self.element_finder.find(locator)
        if element is not None:
            return True
        return False
