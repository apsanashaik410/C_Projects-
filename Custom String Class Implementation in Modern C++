#include <iostream>
#include <cctype>
using namespace std;

class String
{
    char *p;

    int length(const char *s) const
    {
        int i = 0;

        while(s[i] != '\0')
            i++;

        return i;
    }

    void copy(char *d, const char *s) const
    {
        int i = 0;

        while(s[i] != '\0')
        {
            d[i] = s[i];
            i++;
        }

        d[i] = '\0';
    }

    int compare(const String &s) const
    {
        int i = 0;

        while(p[i] != '\0' && s.p[i] != '\0')
        {
            if(p[i] != s.p[i])
                return p[i] - s.p[i];

            i++;
        }

        return p[i] - s.p[i];
    }

public:

    String()
    {
        p = new char[1];
        p[0] = '\0';
    }

    String(const char *s)
    {
        int n = length(s);

        p = new char[n + 1];

        copy(p, s);
    }

    String(const String &s)
    {
        int n = length(s.p);

        p = new char[n + 1];

        copy(p, s.p);
    }

    ~String()
    {
        delete[] p;
    }

    String& operator=(const String &s)
    {
        if(this != &s)
        {
            int n = length(s.p);

            char *temp = new char[n + 1];

            copy(temp, s.p);

            delete[] p;

            p = temp;
        }

        return *this;
    }

    String operator+(const String &s) const
    {
        int l1 = length(p);
        int l2 = length(s.p);

        String temp;

        delete[] temp.p;

        temp.p = new char[l1 + l2 + 1];

        int i, j;

        for(i = 0; i < l1; i++)
            temp.p[i] = p[i];

        for(j = 0; j < l2; j++)
            temp.p[i + j] = s.p[j];

        temp.p[i + j] = '\0';

        return temp;
    }

    char& operator[](int i)
    {
        return p[i];
    }

    const char& operator[](int i) const
    {
        return p[i];
    }

    bool operator>(const String &s) const
    {
        return compare(s) > 0;
    }

    bool operator<(const String &s) const
    {
        return compare(s) < 0;
    }

    bool operator>=(const String &s) const
    {
        return compare(s) >= 0;
    }

    bool operator<=(const String &s) const
    {
        return compare(s) <= 0;
    }

    bool operator==(const String &s) const
    {
        return compare(s) == 0;
    }

    bool operator!=(const String &s) const
    {
        return compare(s) != 0;
    }

    friend ostream& operator<<(ostream &out, const String &s);

    friend istream& operator>>(istream &in, String &s);

    friend String& strcpy(String &s2, const String &s1);

    friend String& strncpy(String &s2, const String &s1, int n);

    friend int strcmp(const String &s2, const String &s1);

    friend int strncmp(const String &s2, const String &s1, int n);

    friend String& strcat(String &s2, const String &s1);

    friend String& strncat(String &s2, const String &s1, int n);

    friend char* strrev(String &s1);

    friend char* strupr(String &s1);

    friend char* strlwr(String &s1);

    friend char* strchr(String &s1, char ch);

    friend char* strrchr(String &s1, char ch);

    friend char* strstr(String &s1, const char *s);

    friend int strlen(const String &s1);
};

ostream& operator<<(ostream &out, const String &s)
{
    out << s.p;

    return out;
}

istream& operator>>(istream &in, String &s)
{
    char *temp = new char[16];

    int capacity = 16;
    int n = 0;
    int ch;

    in >> ws;

    while((ch = in.peek()) != char_traits<char>::eof()
          && !isspace((unsigned char)ch))
    {
        ch = in.get();

        if(n + 1 >= capacity)
        {
            int newcapacity = capacity * 2;

            char *newtemp = new char[newcapacity];

            for(int i = 0; i < n; i++)
                newtemp[i] = temp[i];

            delete[] temp;

            temp = newtemp;

            capacity = newcapacity;
        }

        temp[n++] = ch;
    }

    if(n == 0)
    {
        delete[] temp;
        in.setstate(ios::failbit);
        return in;
    }

    temp[n] = '\0';

    delete[] s.p;

    s.p = temp;

    return in;
}

String& strcpy(String &s2, const String &s1)
{
    int n = 0;

    while(s1.p[n] != '\0')
        n++;

    char *temp = new char[n + 1];

    for(int i = 0; i <= n; i++)
        temp[i] = s1.p[i];

    delete[] s2.p;

    s2.p = temp;

    return s2;
}

String& strncpy(String &s2, const String &s1, int n)
{
    if(n < 0)
        n = 0;

    char *temp = new char[n + 1];

    int i;

    for(i = 0; i < n && s1.p[i] != '\0'; i++)
        temp[i] = s1.p[i];

    for(; i < n; i++)
        temp[i] = '\0';

    temp[n] = '\0';

    delete[] s2.p;

    s2.p = temp;

    return s2;
}

int strcmp(const String &s2, const String &s1)
{
    int i = 0;

    while(s2.p[i] != '\0' && s1.p[i] != '\0')
    {
        if(s2.p[i] != s1.p[i])
            return s2.p[i] - s1.p[i];

        i++;
    }

    return s2.p[i] - s1.p[i];
}

int strncmp(const String &s2, const String &s1, int n)
{
    if(n <= 0)
        return 0;

    for(int i = 0; i < n; i++)
    {
        if(s2.p[i] != s1.p[i])
            return s2.p[i] - s1.p[i];

        if(s2.p[i] == '\0')
            return 0;
    }

    return 0;
}

String& strcat(String &s2, const String &s1)
{
    int l1 = 0, l2 = 0;

    while(s2.p[l1] != '\0')
        l1++;

    while(s1.p[l2] != '\0')
        l2++;

    char *temp = new char[l1 + l2 + 1];

    int i, j;

    for(i = 0; i < l1; i++)
        temp[i] = s2.p[i];

    for(j = 0; j < l2; j++)
        temp[i + j] = s1.p[j];

    temp[i + j] = '\0';

    delete[] s2.p;

    s2.p = temp;

    return s2;
}

String& strncat(String &s2, const String &s1, int n)
{
    if(n < 0)
        n = 0;

    int l1 = 0, l2 = 0;

    while(s2.p[l1] != '\0')
        l1++;

    while(l2 < n && s1.p[l2] != '\0')
        l2++;

    char *temp = new char[l1 + l2 + 1];

    int i, j;

    for(i = 0; i < l1; i++)
        temp[i] = s2.p[i];

    for(j = 0; j < l2; j++)
        temp[i + j] = s1.p[j];

    temp[i + j] = '\0';

    delete[] s2.p;

    s2.p = temp;

    return s2;
}

char* strrev(String &s1)
{
    int i = 0, j = 0;

    while(s1.p[j] != '\0')
        j++;

    j--;

    while(i < j)
    {
        char temp = s1.p[i];

        s1.p[i] = s1.p[j];

        s1.p[j] = temp;

        i++;
        j--;
    }

    return s1.p;
}

char* strupr(String &s1)
{
    int i = 0;

    while(s1.p[i] != '\0')
    {
        if(s1.p[i] >= 'a' && s1.p[i] <= 'z')
            s1.p[i] = s1.p[i] - 32;

        i++;
    }

    return s1.p;
}

char* strlwr(String &s1)
{
    int i = 0;

    while(s1.p[i] != '\0')
    {
        if(s1.p[i] >= 'A' && s1.p[i] <= 'Z')
            s1.p[i] = s1.p[i] + 32;

        i++;
    }

    return s1.p;
}

char* strchr(String &s1, char ch)
{
    int i = 0;

    while(s1.p[i] != '\0')
    {
        if(s1.p[i] == ch)
            return &s1.p[i];

        i++;
    }

    if(ch == '\0')
        return &s1.p[i];

    return NULL;
}

char* strrchr(String &s1, char ch)
{
    int i = 0;

    char *result = NULL;

    while(s1.p[i] != '\0')
    {
        if(s1.p[i] == ch)
            result = &s1.p[i];

        i++;
    }

    if(ch == '\0')
        return &s1.p[i];

    return result;
}

char* strstr(String &s1, const char *s)
{
    if(s[0] == '\0')
        return s1.p;

    for(int i = 0; s1.p[i] != '\0'; i++)
    {
        int j = 0;

        while(s[j] != '\0' && s1.p[i + j] == s[j])
            j++;

        if(s[j] == '\0')
            return &s1.p[i];
    }

    return NULL;
}

int strlen(const String &s1)
{
    int i = 0;

    while(s1.p[i] != '\0')
        i++;

    return i;
}

int main()
{
    String s1;
    String s2("Vector");
    String s3("India");
    String s4(s2);
    String s5;

    cout << "----- CONSTRUCTORS -----" << endl;

    cout << "Default constructor = " << s1 << endl;
    cout << "Parameterized constructor = " << s2 << endl;
    cout << "Copy constructor = " << s4 << endl;

    cout << "\n----- ASSIGNMENT OPERATOR -----" << endl;

    s1 = s3;

    cout << "Assignment = " << s1 << endl;

    cout << "\n----- ADDITION OPERATOR -----" << endl;

    s5 = s2 + s3;

    cout << "Addition = " << s5 << endl;

    cout << "\n----- SUBSCRIPT OPERATOR -----" << endl;

    cout << "s2[0] = " << s2[0] << endl;

    s2[0] = 'v';

    cout << "After modification = " << s2 << endl;

    cout << "\n----- STREAM OPERATORS -----" << endl;

    String input;

    cout << "Enter a string: ";

    cin >> input;

    cout << "Entered string = " << input << endl;

    cout << "\n----- COMPARISON OPERATORS -----" << endl;

    String a("Apple");
    String b("Banana");

    cout << "a > b = " << (a > b) << endl;
    cout << "a < b = " << (a < b) << endl;
    cout << "a >= b = " << (a >= b) << endl;
    cout << "a <= b = " << (a <= b) << endl;
    cout << "a == b = " << (a == b) << endl;
    cout << "a != b = " << (a != b) << endl;

    cout << "\n----- FRIEND STRING FUNCTIONS -----" << endl;

    String f1("Hello");
    String f2("World");
    String f3;

    strcpy(f3, f1);

    cout << "strcpy = " << f3 << endl;

    strncpy(f3, f2, 3);

    cout << "strncpy = " << f3 << endl;

    cout << "strcmp = " << strcmp(f1, f2) << endl;

    cout << "strncmp = " << strncmp(f1, f2, 3) << endl;

    f3 = f1;

    strcat(f3, f2);

    cout << "strcat = " << f3 << endl;

    f3 = f1;

    strncat(f3, f2, 3);

    cout << "strncat = " << f3 << endl;

    String f4("Vector");

    strrev(f4);

    cout << "strrev = " << f4 << endl;

    String f5("vector india");

    strupr(f5);

    cout << "strupr = " << f5 << endl;

    strlwr(f5);

    cout << "strlwr = " << f5 << endl;

    String f6("programming");

    char *p1 = strchr(f6, 'g');

    if(p1 != NULL)
        cout << "strchr = " << p1 << endl;
    else
        cout << "Character not found" << endl;

    char *p2 = strrchr(f6, 'g');

    if(p2 != NULL)
        cout << "strrchr = " << p2 << endl;
    else
        cout << "Character not found" << endl;

    char *p3 = strstr(f6, "gram");

    if(p3 != NULL)
        cout << "strstr = " << p3 << endl;
    else
        cout << "Substring not found" << endl;

    cout << "strlen = " << strlen(f6) << endl;

    return 0;
}
