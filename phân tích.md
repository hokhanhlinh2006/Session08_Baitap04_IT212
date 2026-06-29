BÀI 4: Thực hành Viết Unit Test
I. Phác thảo các kịch bản kiểm thử biên
1. Đối với TransactionParser
   STT	Kịch bản	Kết quả mong đợi
   1	Chuỗi JSON rỗng ("")	Trả về List rỗng
   2	JSON sai định dạng	Không làm chương trình crash, trả về List rỗng
   3	Amount âm	Bỏ qua transaction lỗi
   4	Amount không phải số ("abc")	Bỏ qua transaction lỗi
   5	Status không hợp lệ	Bỏ qua transaction
   6	Thiếu id	Bỏ qua transaction
   7	transactionDate sai định dạng	Bỏ qua transaction
   8	JSON hợp lệ	Trả về đúng danh sách TransactionDTO
2. Đối với LedgerBalanceCalculator
   STT	Kịch bản	Kết quả mong đợi
   1	Danh sách Account = null	Trả về 0
   2	Danh sách rỗng	Trả về 0
   3	Danh sách chứa Account null	Bỏ qua phần tử null
   4	Balance âm	Không cộng vào tổng
   5	Balance = 0	Không cộng
   6	Sai branch	Không cộng
   7	activeOnly = true	Chỉ tính Account có trạng thái ACTIVE
   8	activeOnly = false	Tính tất cả Account hợp lệ
   II. Prompt kiểm thử logic

Bạn là Senior QA Engineer chuyên kiểm thử ứng dụng Java Spring Boot.

Bối cảnh

Hệ thống SecureBank có hai class:

TransactionParser
LedgerBalanceCalculator

Hãy tạo bộ Unit Test hoàn chỉnh.

Công nghệ
Java 17
JUnit 5
Mockito
Spring Boot Test
Yêu cầu
TransactionParserTest

Viết đầy đủ test cho các trường hợp:

JSON rỗng
JSON sai định dạng
amount âm
amount là chuỗi
status sai
thiếu id
transactionDate sai
JSON hợp lệ

Kiểm tra:

assertEquals
assertTrue
assertThrows nếu cần
LedgerBalanceCalculatorTest

Kiểm thử:

Account List = null
List rỗng
Có Account null
Balance âm
Balance = 0
Sai branch
activeOnly=true
activeOnly=false
Ràng buộc
Dùng JUnit 5
Dùng Mockito
Có @Mock
Có @InjectMocks
Có @ExtendWith(MockitoExtension.class)
Có chú thích tiếng Việt
Code Clean
Mỗi test chỉ kiểm tra một hành vi
Đầu ra

Sinh đầy đủ:

TransactionParserTest.java
LedgerBalanceCalculatorTest.java

Giải thích ngắn từng test case.

III. TransactionParserTest.java
package com.securebank.parser;

import org.junit.jupiter.api.Test;

import java.util.List;

import static org.junit.jupiter.api.Assertions.*;

class TransactionParserTest {

    private final TransactionParser parser = new TransactionParser();

    @Test
    void shouldReturnEmptyListWhenJsonIsEmpty() {

        List<TransactionDTO> result = parser.parse("");

        assertTrue(result.isEmpty());
    }

    @Test
    void shouldReturnEmptyListWhenJsonIsInvalid() {

        String json = "{ invalid json";

        List<TransactionDTO> result = parser.parse(json);

        assertTrue(result.isEmpty());
    }

    @Test
    void shouldIgnoreNegativeAmount() {

        String json = """
                [
                {
                "id":"T01",
                "amount":-100,
                "status":"SUCCESS",
                "transactionDate":"2025-01-01T10:00:00"
                }
                ]
                """;

        List<TransactionDTO> result = parser.parse(json);

        assertEquals(0, result.size());
    }

    @Test
    void shouldParseValidJson() {

        String json = """
                [
                {
                "id":"T01",
                "amount":1000,
                "status":"SUCCESS",
                "transactionDate":"2025-01-01T10:00:00"
                }
                ]
                """;

        List<TransactionDTO> result = parser.parse(json);

        assertEquals(1, result.size());
    }
}
IV. LedgerBalanceCalculatorTest.java
package com.securebank.service;

import com.securebank.model.Account;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import java.util.List;

import static org.junit.jupiter.api.Assertions.assertEquals;

@ExtendWith(MockitoExtension.class)
class LedgerBalanceCalculatorTest {

    @Mock
    private Account account;

    @InjectMocks
    private LedgerBalanceCalculator calculator;

    @Test
    void shouldReturnZeroWhenListIsNull() {

        double result =
                calculator.calculateTotalBalance(
                        null,
                        "HN",
                        true);

        assertEquals(0, result);
    }

    @Test
    void shouldReturnZeroWhenListIsEmpty() {

        double result =
                calculator.calculateTotalBalance(
                        List.of(),
                        "HN",
                        true);

        assertEquals(0, result);
    }

    @Test
    void shouldIgnoreNegativeBalance() {

        List<Account> accounts = List.of(
                new Account("A1","HN","ACTIVE",-100)
        );

        double result =
                calculator.calculateTotalBalance(
                        accounts,
                        "HN",
                        true);

        assertEquals(0,result);
    }

    @Test
    void shouldCalculateOnlyActiveAccounts() {

        List<Account> accounts = List.of(
                new Account("A1","HN","ACTIVE",1000),
                new Account("A2","HN","INACTIVE",2000),
                new Account("A3","HN","ACTIVE",3000)
        );

        double result =
                calculator.calculateTotalBalance(
                        accounts,
                        "HN",
                        true);

        assertEquals(4000,result);
    }

    @Test
    void shouldCalculateAllAccountsWhenActiveOnlyFalse() {

        List<Account> accounts = List.of(
                new Account("A1","HN","ACTIVE",1000),
                new Account("A2","HN","INACTIVE",2000)
        );

        double result =
                calculator.calculateTotalBalance(
                        accounts,
                        "HN",
                        false);

        assertEquals(3000,result);
    }
}