from SeleniumLibrary.keywords.tableelement import TableElementKeywords as _tableelementkeywords
from SeleniumLibrary.base import keyword

class TableElementKeywordsExtender(_tableelementkeywords):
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
    
    @keyword
    def convert_table_to_dictionary(self, table_locator, loglevel='INFO'):
        keys=[]
        list=[]
        table=self.element_finder.find(table_locator)
        if table:
            rows = table.find_elements_by_xpath("./thead/tr")
            rows.extend(table.find_elements_by_xpath("./tbody/tr"))
            rows.extend(table.find_elements_by_xpath("./tfoot/tr"))
            if rows:
                for i, row in enumerate(rows):
                    cells = row.find_elements_by_tag_name('th')
                    cells.extend(row.find_elements_by_tag_name('td'))
                    if cells:
                        dic={}
                        if i==0:
                            for cell in cells:
                                keys.append(cell.text.strip())
                        else:
                            for j, cell in enumerate(cells):
                                if keys[j]=="":
                                    continue
                                else:
                                    dic[keys[j]]=cell.text.strip()
                            list.append(dic)
        return list            
                    
    @keyword
    def get_table_cell_by_colname(self, table_locator, row, colname, is_equal=False, loglevel='INFO'):
        row_index=int(row)
        table=self.element_finder.find(table_locator)
        if table:
            rows = table.find_elements_by_xpath("./thead/tr")
            if row_index >= len(rows) or row_index < 0:
                rows.extend(table.find_elements_by_xpath("./tbody/tr"))
            if row_index >= len(rows) or row_index < 0:
                rows.extend(table.find_elements_by_xpath("./tfoot/tr"))
            if rows:
                column_index=self._get_colNum_by_colname(rows[0], colname, is_equal)
                if row_index < len(rows):
                    cells = rows[row_index].find_elements_by_tag_name('th')
                    cells.extend(rows[row_index].find_elements_by_tag_name('td'))
                    if column_index < len(cells):        
                        return cells[column_index].text.strip()
        self.ctx.log_source(loglevel)
        raise AssertionError("Cell in table %s in row %s in column with name %s could not be found" % (table_locator, str(row), colname))

    @keyword
    def get_table_column_by_colname(self, table_locator, colname, is_equal=False, loglevel='INFO'):
        table=self.element_finder.find(table_locator)
        if table:
            rows = table.find_elements_by_xpath("./thead/tr")
            rows.extend(table.find_elements_by_xpath("./tbody/tr"))
            rows.extend(table.find_elements_by_xpath("./tfoot/tr"))
            if rows:
                column_index=self._get_colNum_by_colname(rows[0], colname, is_equal)
                column=[]
                for i, row in enumerate(rows):
                    if i==0:
                        continue
                    cells = row.find_elements_by_tag_name('th')
                    cells.extend(row.find_elements_by_tag_name('td'))
                    if column_index < len(cells):        
                        column.append(cells[column_index].text.strip())
                return column
        self.ctx.log_source(loglevel)
        raise AssertionError("column with name %s in table %s could not be found" % (colname, table_locator))
    
    def _get_colNum_by_colname(self, table_row, colname, is_equal):
        column_index=0        
        cells=table_row.find_elements_by_tag_name('th')
        if not cells:
            cells=table_row.find_elements_by_tag_name('td')
        for i, cell in enumerate(cells):
            column_index=i
            coltext=cell.text.strip()
            if coltext == "":
                continue
            if is_equal:
                if colname == coltext:
                    break
            else:
                if colname in coltext:
                    break
        return column_index
