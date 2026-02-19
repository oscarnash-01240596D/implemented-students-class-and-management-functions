# implemented-students-class-and-management-functions
create a basic student class and management functions(addstudents,viewstudents)
#include <string>

class Student {
private:
    std::string name;
    int age;
    std::string studentID;

public:
    // Constructor
    Student(const std::string &name, int age, const std::string &studentID) {
        this->name = name;
        this->age = age;
        this->studentID = studentID;
    }

    // Getter methods
    std::string getName() const {
        return name;
    }

    int getAge() const {
        return age;
    }

    std::string getStudentID() const {
        return studentID;
    }

    // Setter methods
    void setName(const std::string &name) {
        this->name = name;
    }

    void setAge(int age) {
        this->age = age;
    }

    void setStudentID(const std::string &studentID) {
        this->studentID = studentID;
    }
};
