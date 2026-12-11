# اختبار جودة v4: دالة JavaScript للتحقق من رقم موبايل مصري

- الموظف: محمد
- الحالة: تسليم
- الأولوية: متوسطة
- التاريخ: 2026-12-11T22:18:57.807Z

## النتيجة المسلَّمة

function validateEgyptianPhoneNumber(phoneNumber) {
  if (typeof phoneNumber !== 'string') {
    return { isValid: false, error: 'Input must be a string' };
  }
  
  const cleanedNumber = phoneNumber.trim();
  const egyptianRegex = /^(010|011|012|015)\d{8}$/;
  
  if (!egyptianRegex.test(cleanedNumber)) {
    return { isValid: false, error: 'Invalid Egyptian mobile number format' };
  }
  
  return { isValid: true, operator: cleanedNumber.substring(0, 3) };
}

const testCases = [
  { input: '01012345678', expected: true },
  { input: '01198765432', expected: true },
  { input: '01234567890', expected: true },
  { input: '01555555555', expected: true },
  { input: '01912345678', expected: false },
  { input: '0101234567', expected: false }
];

testCases.forEach((test, index) => {
  const result = validateEgyptianPhoneNumber(test.input);
  console.log(`Test ${index + 1}: Expected ${test.expected}, Got ${result.isValid}`);
});

## التقرير

تم تسليم دالة JavaScript كاملة للتحقق من أرقام الهواتف المصرية مع حالات الاختبار الخاصة بها بشكل مباشر وجاهز للاستخدام.
