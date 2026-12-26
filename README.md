# fibonacci //这是fibonacci数列
    #include <iostream>
    #include <vector>
    #include <cstdint>
    #include <fstream>
    #include <string>
    using namespace std;




    static const uint64_t BASE = 1000000000000000000ULL; // 18 digits





    static void addInPlace(vector<uint64_t>& a, const vector<uint64_t>& b) {
        size_t n = b.size();
        if (a.size() < n) a.resize(n, 0);

        unsigned __int128 carry = 0;
        for (size_t i = 0; i < n; ++i) {
            unsigned __int128 sum = (unsigned __int128)a[i] + b[i] + carry;
            a[i] = (uint64_t)(sum % BASE);
            carry = sum / BASE;
        }
        for (size_t i = n; carry != 0 && i < a.size(); ++i) {
            unsigned __int128 sum = (unsigned __int128)a[i] + carry;
            a[i] = (uint64_t)(sum % BASE);
            carry = sum / BASE;
        }
        if (carry != 0) a.push_back((uint64_t)carry);
    }

    static void writeVec(const vector<uint64_t>& v, ostream& out) {
        out << v.back(); // highest limb, no leading zeros
        for (int i = (int)v.size() - 2; i >= 0; --i) {
            uint64_t x = v[i];
            char buf[19];
            for (int j = 17; j >= 0; --j) {
             buf[j] = char('0' + (x % 10));
                x /= 10;
            }
            out.write(buf, 18);
        }
    }



    int main() {
        // ========================== 
        int startYear = 1;//这是开始的
        int endYear = 100;//这是终止的 
        string filename = "fibonacci.txt";//文件名可以改 ，数列会存到这里 
        // ============================
    
        vector<uint64_t> a, b;
        a.reserve(4096);
        b.reserve(4096);
        a.push_back(1);
        b.push_back(1);
    
        ofstream out(filename.c_str(), ios::binary);
        static char filebuf[1 << 22]; // 4 MB
        out.rdbuf()->pubsetbuf(filebuf, sizeof(filebuf));
    
        int year = 1;
        bool useA = true;	
    
        while (year <= endYear) {
            if (year >= startYear) {
                writeVec(useA ? a : b, out);
                out << " -- " << year << '\n';
            }
    
            if (useA) addInPlace(a, b);
            else addInPlace(b, a);
    
            useA = !useA;
            ++year;
        }
    
        out.close();
        cout << "Done." << endl;
        return 0;
    }
